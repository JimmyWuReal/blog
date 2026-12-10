---
title: DSU
description: 併查集原理及使用
date: 2026-12-09
difficulty: 3
---

如果今天給你一張圖，其中有 $N$ 個點、$M$ 條邊，想要知道 $a, b$ 兩點是否連接可以用已知的 BFS 來找，但這樣時間複雜度是 $O(N+M)$ 如果有多筆查詢，就會是 $O(Q \cdot (N + M))$，此時我們會使用併查集 (Disjoint Set Union 簡稱 DSU)。

DSU 的原理就是每個點都有一個根節點，且連通的點最後都會到同一個根節點，只要確認根節點相不相同就可以知道有沒有連接，在優化過後，時間幾乎是 $O(1)$ 

## 程式

我通常喜歡建立一個 `class` 來用 DSU，有些人會直接寫，沒有好壞之分

結構像這樣

```cpp
class DSU {
public: 
    vector<int> parent, sz; 

    DSU() { ... }

    int find() { ... }

    bool same() { ... }

    bool unite() { ... }
}; 
```

一開始建立兩個陣列 `parent` 和 `sz` 負責記錄根節點和那一團的大小，一開始 `parent` 都指向自己 `sz` 都是 `1`

```cpp
vector<int> parent, sz; 

DSU(int n) {
    parent.resize(n); 
    sz.assign(n, 1); 
    for (int i=0; i<n; i++) parent[i]=i; 
}
```

接下來是找 `x` 的父節點，如果指向自己，就回傳自己，如果不是就往上一層找

同時每一層都設那個數為最終的根節點，所以一趟下來所有經過的點都會設為最後的根節點

如果不優化樹會變成長鏈，退化為 $O(N)$

```cpp
int find(int x) {
    if (parent[x]==x) return x; 
    return parent[x]=find(parent[x]); 
}
```

`same` 回傳兩個的根節點是否一樣

```cpp
bool same(int a, int b) {
    return find(a)==find(b); 
}
```

`unite` 把兩個點連接，如果已經連接回傳 `false` 

同時要將大小較小的連到大小大的，較節省時間

```cpp
bool unite(int a, int b) {
    a=find(a); b=find(b); 
    if (a==b) return false; 
    if (sz[a]<sz[b]) swap(a, b); // a 大小一定大
    parent[b]=a; // 將 b 的根節點連接到 a 的根節點
    sz[a]+=sz[b]; 
    return true; 
}
```

合起來就變這樣了

```cpp=
class DSU {
public: 
    vector<int> parent, sz; 

    DSU(int n) {
        parent.resize(n); 
        sz.assign(n, 1); 
        for (int i=0; i<n; i++) parent[i]=i; 
    }

    int find(int x) {
        if (parent[x]==x) return x; 
        return parent[x]=find(parent[x]); 
    }

    bool same(int a, int b) {
        return find(a)==find(b); 
    }

    bool unite(int a, int b) {
        a=find(a); b=find(b); 
        if (a==b) return false; 
        if (sz[a]<sz[b]) swap(a, b); 
        parent[b]=a; 
        sz[a]+=sz[b]; 
        return true; 
    }
}; 
```

實際運用像這樣

```cpp
DSU dsu(n); // 建立大小為 n 的 DSU 
dsu.unite(0, 1); // 將 0 和 1 連接
if (dsu.same(0, 1)) { ... } // 如果 0 和 1 連接
```