从零开始学习Promise
用过JS异步处理的同学应该都认识Promise，然而有时我在用的时候发现并不是很了解它，于是决定扒一扒它的实现。
异步回调
Promise解决的就是异步任务处理问题，让我们从最简单的回调开始。假设我们有一个异步任务asyncJob1，它执行完成后要执行asyncJob2，用回调的方式就是：
// asyncJob2作为参数传入asyncJob1，在它完成后调用
asyncJob1(asyncJob2)

// asyncJob1的代码可能是
function asyncJob1(callback) {
    // some task to get the 'result'
    // ...
    callback(result);
}
这样做有什么问题呢？callback的控制权在asyncJob1里面了，并且考虑一下有n个异步任务会是什么样子：
asyncJob1(param, function(job1Result) {
    asyncJob2(job1Result, function (job2Result) {
        asyncJob3(job2Result, function (job3Result) {
            alert('we are done');
        }
    });
})
回调越多嵌套越深，这就是所谓的回调地狱（callback hell）。
下一步我们把控制权交出来。
控制反转
稍稍把代码修改一下：
function asyncJob1() {
    // some task to get the 'result'
    // ...
    return function (callback) {
        callback(result);
    }
}
那么调用的方式就是
asyncJob1()(function (job1Result) {
});
更语义化和友好一点，为了说明“干完某个事后，再处理另外一件事”，我们返回一个then方法：
function asyncJob1() {
    // some task to get the 'result'
    // ...
    return {
        then: function (callback) {
            callback(result);
        }
    }
}
于是我们在上面的几个任务可以这样调用：这样看起来就有序多了。
asyncJob1(param).then(function (job1Result) {
    return asyncJob2(job1Result);
}).then(function (job2Result) {
    return asyncJob3(job3Result);
}).then(function (job3Result) {
    // finally done
});
看到这里估计有人会说，这些调用根本就不是异步的，先别急，我们继续往下看。
Tip: 在本文结尾有完整的示例代码链接
Promise原型0 -- 最简陋的代码
上面的例子，都是函数执行完成后同步执行回调，为了实现异步处理，我们实现最原始的Promise
var Promise = function () {
    var _callback, _result;

    return {
        resolve: function (result) {
            _result = result;
            if (_callback) {
                _callback(result);
            }
            _callback = null;
        },
        then: function (callback) {
            _callback = callback;
        }
    }
};
于是上面的回调实现就可以变成：
function asyncJob1(param) {
    var promise = Promise();
    setTimeout(function monkey() {
        var result = param + ' with job1';
        promise.resolve(result);
    }, 100);
    return promise;
}

asyncJob1('monkey').then(function (result) {
    console.log('we are done', result);
});
Promise原型1 -- 支持多个回调
有时我们会希望在某件事完成之后，可以同时做其他的多件事情，为此我们修改Promise，增加回调队列：
var Promise = function () {
    var _pending = [], _result;

    return {
        resolve: function (result) {
            _result = result;
            if (_pending) {
                for (var i = 0, l = _pending.length; i < l; i++) {
                    _pending[i](_result);
                }
            }
            _pending = null;
        },
        then: function (callback) {
            _pending.push(callback);
        }
    }
};
于是在job1后可以添加多个回调
var job1 = asyncJob1('monkey');
job1.then(function (result) {
    console.log('we are done1:', result);
});

job1.then(function (result) {
    console.log('we are done2:', result);
});
这样之后可能还不够，因为如果另外一个回调是异步处理的话，可能就没法得到结果了。比如
var job1 = asyncJob1('monkey');
job1.then(function (result) {
    console.log('we are done1:', result);
});

setTimeout(function () {
    job1.then(function (result) { // then调用时已经报错了
        console.log('we are done2:', result); // 此处没有打印
    });
}, 1000);
我们在then中增加一个判断，如果已经resolve过了，则直接执行回调：这样处理后上面的'done2'就可以输出了
var Promise = function () {
    ...
    return {
        ...
        then: function (callback) {
            if (_pending) {
                _pending.push(callback);
            } else {
                callback(_result);
            }
        }
    }
};
Promise原型2 -- 安全性
以上的Promise返回后，外部可以直接访问then、resolve这两个方法，然而外部应该只关心then，resolve方法不应该暴露出去，防止外部调用resolve修改了Promise的状态。于是我们把代码修整如下：
var Deferred = function () {
    ...
    return {
        ...
        promise: {
            then: function (callback) {
                ...
            }
        }
    }
};
以上只列出了修改的代码，可以看出这个改动很小，其实就是给then封装多了一层，调用的方式就变成如下：
function asyncJob1(param) {
    var defer = Deferred();
    setTimeout(function () {
        var result = param + ' with job1';
        defer.resolve(result);
    }, 100);
    return defer.promise;
}

asyncJob1('monkey').then(function (result) {
    console.log('we are done', result);
});
Promise原型3 -- 链式调用
截到目前为止，我们的promise原型还不能实现链式调用，比如这样调用的话，第二个then就会报错
asyncJob1('monkey').then(function (job1Result) {
    return asyncJob2(job1Result);
}).then(function (job2Result) {  // <-- 此处的then会报错
    console.log('we are done', job2Result);
});
链式调用是promise很重要的特性，为了实现链式调用，我们要实现：
• then方法也返回一个promise
• 返回的promise必须要用传给then方法函数的返回值，来设置（resolve）自己的result。
• 传递给then方法的函数，必须返回promise或值 
o 如果返回的是promise，则必须等待这个promise处理后，才设置result
o 如果返回的是值，则直接设置result
看着是不是很拗口？我也觉得，我们先来看看代码实现：
var Deferred = function () {
    var _pending = [], _result;

    return {
        resolve: function (result) {
            _result = result;
            if (_pending) {
                for (var item, r, i = 0, l = _pending.length; i < l; i++) {
                    item = _pending[i];
                    r = item[1](_result);
                    // 如果回调的结果返回的是promise(有then方法), 则调用then方法并将resolve方法传入
                    if (r && typeof r.then === 'function') {
                        r.then.call(r, item[0].resolve);
                    } else {
                        item[0].resolve(_result);
                    }
                }
            }
            _pending = null;
        },
        promise: {
            then: function (callback) {
                // 创建一个新的defer并返回, 并且将defer和callback同时添加到当前的pending中。
                var defer = Deferred();
                if (_pending) {
                    _pending.push([defer, callback]);
                } else {
                    callback(_result);
                }
                return defer.promise;
            }
        }
    }
};
执行以下代码，我们能得到：'we are all done! monkey with job1 with job2'的输出
asyncJob1('monkey').then(function cbForJob1(job1Result) {
    return asyncJob2(job1Result);
}).then(function cbForJob2(job2Result) {
    console.log('we are all done!', job2Result);
});
我们来看看'monkey'是如何级联传递下去的：
1. 首先在asyncJob1中接收了'monkey'，然后返回一个promise（标记为pJob1）
2. pJob1的then被调用，并接受cbForJob1作为回调函数，然后又返回一个新的promise（标记为ppJob1）
3. 接着ppJob1的then被调用，并接受了cbForJob2作为回调函数，它也会返回一个新的promise，不过这个promise没有被继续使用，可以忽略
4. 然后job1完成：100ms后将'monkey'设置为'monkey with job1'作为job1Result，并以该值resolve了pJob1，即作为cbForJob1的回调函数参数，调用了cbForJob1（注意它的返回值，在第6步会用到）
5. asyncJob2被调用，接受job1Result作为参数，然后返回一个promise（标记为pJob2）
6. 此时返回的promise（pJob2）就会被第4步的resolve使用，将ppJob1的resolve方法作为pJob2的then方法的参数传入
7. 然后pJob2完成：100ms后将'monkey with job1'设置为'monkey with job1 with job2'作为job2Result，并以该值resolve了pJob2，注意pJob2的pending回调其实是ppJob1的resolve方法，所以pJob2的resolve调用时，其实就调用了ppJob1的resolve，也就调用了cbForJob2这个回调函数（见第3步），'monkey'这个值就这样被级联传递下去了。
看到这里如果还觉得晕的话，可以尝试在示例代码中添加上一些日志输出（源码中注释的输出部分），看一下它们的执行顺序以及resolve的值是如何传递的，就容易明白了
Promise原型4 -- 错误分支
以上的Promise都是只有成功的resolve调用，我们平时在使用的Promise都能接受3个回调：resolve、reject、progress。在ajax调用时一般都要处理成功（resolve）和失败（reject）的情况，progress相对用得较少，这里只是为了说明原理，只实现resolve和reject。
为了实现可以reject，我们要引入一个promise的状态，记录它是被resolve还是reject过
var Deferred = function () {
    var _pending = [], _result, _reason;
    var _this = {
        resolve: function (result) {
            if (_this.promise.status !== 'pending') {
                return;
            }
            _this.promise.status = 'resolved';
            _result = result;
            for (var item, r, i = 0, l = _pending.length; i < l; i++) {
                item = _pending[i];
                r = item[1](_result);
                // 如果回调的结果返回的是promise(有then方法), 则调用then方法并将resolve方法传入
                if (r && typeof r.then === 'function') {
                    r.then.call(r, item[0].resolve, item[0].reject);
                } else {
                    item[0].resolve(_result);
                }
            }
        },
        reject: function (reason) {
            if (_this.promise.status !== 'pending') {
                return;
            }
            _this.promise.status = 'rejected';
            _reason = reason;
            for (var item, r, i = 0, l = _pending.length; i < l; i++) {
                item = _pending[i];
                r = item[2](_reason);
                if (r && typeof r.then === 'function') {
                    r.then.call(r, item[0].resolve, item[0].reject);
                } else {
                    item[0].reject(_reason);
                }
            }
        },
        promise: {
            then: function (onResolved, onRejected) {
                // 创建一个新的defer并返回, 并且将defer和callback同时添加到当前的pending中。
                var defer = Deferred();
                var status = _this.promise.status;
                if (status === 'pending') {
                    _pending.push([defer, onResolved, onRejected]);
                } else if (status === 'resolved') {
                    onResolved(_result);
                } else if (status === 'rejected') {
                    onRejected(_reason);
                }
                return defer.promise;
            },
            status: 'pending'
        }
    };

    return _this;
};
为了简单起见，reject的代码和resolve差不多，可以抽取一下减少多余的代码（见源码）
Promise原型5 -- 融入异步
在上面的所有调用中，resolve或reject里的回调调用都是同步的，这取决于回调的实现。如果回调本身是同步的，就可能会出问题。比如按上面的promise4的代码，把job的调用中的setTimeout去掉，就会得不到结果：
function asyncJob1(param, isOk) {
    var defer = Deferred();
    //setTimeout(function () {
        var result = param + ' with job1';
        if (isOk) {
            defer.resolve(result);
        } else {
            defer.reject('job1 fail');
        }
    //}, 100);
    return defer.promise;
}

function asyncJob2(param, isOk) {
    var defer = Deferred();
    //setTimeout(function () {
        var result = param + ' with job2';
        if (isOk) {
            defer.resolve(result);
        } else {
            defer.reject('job2 fail');
        }
    //}, 100);
    return defer.promise;
}

asyncJob1('monkey', true).then(function (job1Result) {
    return asyncJob2(job1Result, true);
}).then(function (job2Result) {
    console.log('we are all done!', job2Result); // 无输出
});
所以我们要确保这些调用都是异步的，这里只是简单地用setTimeout来示意处理，这样之后像上面的调用也有结果输出了。
var Deferred = function () {
    var _pending = [], _result, _reason;
    var _this = {
        resolve: function (result) {
            if (_this.promise.status !== 'pending') {
                return;
            }
            _result = result;

            setTimeout(function () {
                processQueue(_pending, _this.promise.status = 'resolved', _result);
                _pending = null;
            }, 0);
        },
        reject: function (reason) {
            if (_this.promise.status !== 'pending') {
                return;
            }
            _reason = reason;

            setTimeout(function () {
                processQueue(_pending, _this.promise.status = 'rejected', null, _reason);
                _pending = null;
            }, 0);
        },
        promise: {
            then: function (onResolved, onRejected) {
                // 创建一个新的defer并返回, 并且将defer和callback同时添加到当前的pending中。
                var defer = Deferred();
                var status = _this.promise.status;
                if (status === 'pending') {
                    _pending.push([defer, onResolved, onRejected]);
                } else if (status === 'resolved') {
                    onResolved(_result);
                } else if (status === 'rejected') {
                    onRejected(_reason);
                }
                return defer.promise;
            },
            status: 'pending'
        }
    };

    function processQueue(pending, status, result, reason) {
        var item, r, i, l, callbackIndex, method, param;
        if (status === 'resolved') {
            callbackIndex = 1;
            method = 'resolve';
            param = result;
        } else {
            callbackIndex = 2;
            method = 'reject';
            param = reason;
        }
        for (i = 0, l = pending.length; i < l; i++) {
            item = pending[i];
            r = item[callbackIndex](param);
            // 如果回调的结果返回的是promise(有then方法), 则调用then方法并将resolve方法传入
            if (r && typeof r.then === 'function') {
                r.then.call(r, item[0].resolve, item[0].reject);
            } else {
                item[0][method](param);
            }
        }
    }

    return _this;
};
总结
本文尝试从0开始说明promise的由来及原理，promise的核心是在异步调用，以及链式调用（分别在上面的promise5、promise3示例），但是直到第5个迭代promise5也只是一个很基础的版本，没有异常处理、progress回调等等，离我们平常用的promise还差很远。
本人才疏学浅，文字和代码也比较简陋，如有错误请各位指正。
番外 -- 关于promise的嵌套调用及疑问
我写本文的初衷是，在使用angular的$q的嵌套调用时发现的不像我期望那样，比如我们有一个任务，然后还有一个对此任务的封装处理，最后再在外面调用这个封装：
var $q = $q; // 此处$q是angular的$q，但如果用 node 中的那个q也是一样的结果（https://github.com/kriskowal/q）

// 我们用isOk参数来模拟一个异步任务的成功or失败
function asyncJob1(param, isOk) {
    var defer = $q.defer();
    setTimeout(function () {
        var result = param + ' with job1';
        if (isOk) {
            defer.resolve(result);
        } else {
            defer.reject('job1 fail');
        }
    }, 100);
    return defer.promise;
}

function asyncJob1Wrap(param, isOk) {
    return asyncJob1(param, isOk).then(function (result) {
        // do something with the result
        // ...
        // and return the result finally
        return result;
    }, function (reason) {
        // just return the reason
        return reason;
    });
}

// 成功的调用，输出 'wrap true succ monkey with job1'
asyncJob1Wrap('monkey', true).then(function (result) {
    console.log('wrap true succ', result);
}, function (reason) {
    console.log('wrap true fail', reason);
});

// 失败的调用，我期望的输出是'wrap false fail job1 fail', 但事实上输出的是'wrap false succ job1 fail'
asyncJob1Wrap('monkey', false).then(function (result) {
    console.log('wrap false succ', result);
}, function (reason) {
    console.log('wrap false fail', reason);
});
为什么我会期望这样的输出呢，因为我觉得这样写很多defer很难看，想着可以直接return返回结果，见下面的代码：
function asyncJob1(param, isOk) {
    var defer = $q.defer();
    setTimeout(function () {
        var result = param + ' with job1';
        if (isOk) {
            defer.resolve(result);
        } else {
            defer.reject('job1 fail');
        }
    }, 100);
    return defer.promise;
}

// 这是一个包装任务，对上面的处理做封装，因为可能涉及其他业务逻辑，需要一并处理完了再返回
function asyncJob1Wrap(param, isOk) {
    // 原本我也是新建一个新的promise
    var defer = $q.defer();
    asyncJob1(param, isOk).then(function (result) {
        // do something with the result
        // ...
        // 但觉得本来也没有返回新的结果，新建一个promise显示有点臃肿，特别是如果我们还有
        // aysncJob1WrapWrap 再包装，又得在里面新建promise
        defer.resolve(result);
        // return result;
    }, function (reason) {
        // just return the reason
        defer.reject(reason);
        // return reason; // 为什么失败的情况就不能像这样直接return呢？
    });
    return defer.promise;
}
但事实上是不行的，用$q或q（上面提到的），在失败的情况下返回的都不是我期望的结果。
不过上文实现的promise的原型，在嵌套调用时失败的情况下是能得到我期望的结果的。
所以这里也有个疑问，规范中的promise为什么在嵌套调用的时候，失败的情况并不是一直reject，而是resolve了？（在上面的例子中，没有输出'wrap false fail job1 fail', 而输出了'wrap false succ job1 fail'）
Demo Source Code
https://github.com/liangjingzhan/learning-promise
参考
https://segmentfault.com/a/1190000000586666
http://acgtofe.com/posts/2015/03/promise-from-zero/
angular $q source code
—
Reply to this email directly or view it on GitHub. 
