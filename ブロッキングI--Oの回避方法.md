### 参考
+ 
+ 
+ 


### 
1. プロセス : fork(unix), 疑似fork(windows)
2. スレッド : pthread(unix), windows thread(windows), C++標準 threadクラス
3. I//Oの多重化 : イベントループ + 待機関数, select, poll, epoll, kqueue (unix), WaitForOneObject, WaitForMultiObjects (windows)
4. 非同期I//O : 内部実装は, OSによる. (カーネル領域にメモリ確保+ワーカースレッド etc...)


