### 参考
+ ブロッキングIOの回避方法 https://blog.shibayu36.org/entry/20120101/1325418188
+ ブロッキングIOと非同期IOの違い https://blog.takanabe.tokyo/2015/03/ノンブロッキングi/oと非同期i/oの違いを理解する/
+ IOの多重化 https://christina04.hatenablog.com/entry/io-multiplexing
+ https://qiita.com/gwappa/items/63f1139d9cb83892121b


### ブロッキングIOの回避方法
1. プロセス : fork(unix), 疑似fork(windows)
2. スレッド : pthread(unix), windows thread(windows), C++標準 threadクラス
3. I/Oの多重化 : イベントループ + 待機関数, select, poll, epoll, kqueue (unix), WaitForOneObject, WaitForMultiObjects (windows)
4. 非同期I/O : 内部実装は, OSによる. (カーネル領域にメモリ確保+ワーカースレッド etc...)




