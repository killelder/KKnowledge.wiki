# DataStructure  
數據按照順序和位置儲存的, 就是資料結構  
  
### DS-1 : 列表(List)  
data後面帶著指標, 指向下一個data  
方便資料插入刪除, 因為只要把指標為製作修改就好  
但讀取很費時  
  
### DS-2 : 陣列(Array)  
data緊鄰著data, 直接存取每個data的下一個位置就是下一個data  
可快速存取(直接對該位置做存取)  
但插入刪除就很麻煩  
  
### DS-3 : 堆疊(Stack)  
Last in First Out  
  
### DS-4 : 佇列(Queue)  
FIFO  
  
### DS-5 : 雜湊(Hash)  
利用key來存data, Hash Table太小會造成太多碰撞  
Hash Table太大則可能造成記憶體空間浪費  
  
### DS-6 : 堆積(Heap)  
用於實踐優先佇列(Priority Queue), 
數據是按照順序存放, 通常用二元樹來表示  
堆積存data的時候會在最尾端加入數據, 然後持續與父節點比較直到不能往上移動  
堆積取data的時候先把頂端pop out, 然後把底層的data拉到頭部, 再持續的對子節點比較  
以形成正確的堆積格式  
  
### DS-7 : 二元搜尋樹(Binary Search Tree)  
左邊的數字必須比右邊小, 右邊的數字必須比左邊大(父節點亦要加入比較)  
在判斷的時候, 只需要判斷比該節點大就可以決定要向左還向右  
  
