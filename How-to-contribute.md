# 1. Get familiar with rules

* Pep8 code style check should be passed
* Function docstring should be allied with sphinx formats:

```python
    def lock(self, blocking=True):                                                                     
          """                                                                                            
          lock the file                                                                                  
                                                                                                         
          :return:                                                                                       
              return False if locking fails                                                              
                                                                                                         
          :raise Exception:                                                                                                                                                  
              raise cup.err.LockFileError if blocking is False and                                       
              the lock action failed                                                                     
          """                                                                                            
          flags = 0x1                                                                                    
          if FILELOCK_SHARED == self._locktype:                                                          
              flags = FILELOCK_SHARED         
```
 


# 2. Write your code

# 3. Start a pull
