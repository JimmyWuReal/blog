---
title: Prefix Sum 
description: 前綴和用法
date: 2026-12-08
difficulty: 2
---

假設今天有一個陣列，想知道從第 $i$ 個一直加到第 $j$ 個的總和，如果只要做一次很簡單，掃一遍就好，但如果要處理 $M$ 個，時間就是 $O(M \cdot N)$ ，有一點點多，在這個時候就可以使用一個技巧，叫 **前綴和 (Prefix Sum)**

前綴和的運作方法就是先算出從第 $0$ 個數加到每一個數的總和，也就是前綴和，這時候，要算出從 $i$ 加到 $j$，只要用 $0$ 到 $j$ 個減掉從 $0$ 到 $i-1$ 的，就是 $i$ 到 $j$，計算前綴和只要 $O(N)$ 之後每個查詢 $O(1)$，加起來就是 $O(N+M)$，少了許多

## 實作

假設有個陣列 `a` 
```cpp
vector<int> a={ ... };
```

建立前綴和，`pre[i+1]` 為 `a[0]` 加到 `a[i]`
```cpp
int N=a.size(); 

vector<long long> pre(N+1); // 常用 long long 因為容易溢位
pre[0]=0; 

for (int i=0; i<N; i++) {
    pre[i+1]=pre[i]+a[i]; 
}
```

找 $i$ 加到 $j$ 的總和 ( $i \le j$ )
```cpp
int x=pre[j+1]-pre[i]; 
```