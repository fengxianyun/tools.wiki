# coding: utf-8
'''
Created on 2017年9月22日

@author: 10226475
'''
import traceback


def check(message=None, log=None, mycheck=None):
    def _deco(func):
        def wapper(*args, **kwargs):
            if message:
                if log:
                    log.info(u'开始{}'.format(message))
                else:
                    print u'开始{}'.format(message)
            try:
                result = func(*args, **kwargs)
                if mycheck:
                    check_result = mycheck(result)
                    if log:
                        log.info(check_result)
                    else:
                        print check_result
            except:
                if message:
                    if log:
                        log.error(u'{}失败'.format(message))
                        log.error(u'{}'.format(traceback.format_exc()))
                    else:
                        print u'{}失败'.format(message)
                        print u'{}'.format(traceback.format_exc())
                    return
                else:
                    a = selfException()
                    raise a
            if message:
                if log:
                    if result:
                        log.info(u'{}成功'.format(message))
                    else:
                        log.error(u'{}失败'.format(message))
                else:
                    if result:
                        print u'{}成功'.format(message)
                    else:
                        print u'{}失败'.format(message)
            return result
        return wapper
    return _deco


class selfException(BaseException):
    def __init__(self):
        self.val = traceback.format_exc()

    def __str__(self, *args, **kwargs):
        return str(self.val)


if __name__ == '__main__':
    
    @check()
    def test(a):
        a.append(1)
    print test(1)
