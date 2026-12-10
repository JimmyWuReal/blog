---
title: MST
description: 利用 Kruskal’s Algorithm 及 DSU 找出最小生成樹
date: 2026-12-09
difficulty: 4
tags: graph
pre: dsu
---

假設今天有一張圖，有 $N$ 個點，並且有 $M$ 條可以建造的邊，且每一條邊都有建造的成本，每條邊可以不一樣，你想要找到一個方法來建造這些路，讓每一個點都可以到達其他點，且成本最小。

這個方法就叫做最小生成樹 (Minimum Spanning Tree 簡稱MST)

找到 MST 的方法有許多種，最簡單的是 Kruskal's Algorithm ，也是這邊教的，方法就是利用 [併查集](../data-structures/dsu.md)，然後將邊由成本小排到大，然後依序檢查每一條邊，如果兩個點還沒有連接就將其連接，並計算成本。

因為每次選的邊，都一定是目前連接兩團點裡面最便宜的一個。要把那兩團連接起來，一定需要一條跨過去的邊，選的一定就是最便宜的那條。

寫法: 
1. 把所有邊存成 `{cost, a, b}` 
2. 按照成本由小到大排序
3. 依序對每條邊做 `dsu.unite(a, b)`，回傳 `true` 就加上成本

最後如果實際的邊數量不是 $N-1$ 就一定不會全部連接

時間大約是 $O(M \log M)$

## 實作

以 [CSES - Road Reparation](https://cses.fi/problemset/task/1675) 為例

### 題目

有 $N$ 個城市， $M$ 個道路，所有道路都壞了，找出最小花費把其中一些道路修好讓讓所有城市都連接起來，不行回傳 `IMPOSSIBLE`

先輸入一行 $N, M$ 
接下來 $M$ 行各有三個數 $a, b, cost$ 代表連接 $a, b$ 的邊修好花 $cost$ 

> $1 \le N \le 10^5$
> $1 \le M \le 2 \cdot 10^5$
> $1 \le a, b \le N$
> $1 \le cost \le 10^9$  

### 分解

DSU 部分跳過，要知道原理看 [DSU](../data-structures/dsu.md)

首先輸入，邊用 `{cost, a, b}` 存方便排序
```cpp
int N, M; cin>>N>>M; 

vector<array<ll, 3>> edges(M); 
for (auto &[cost, a, b] : edges) {
    cin>>a>>b>>cost; 
    a--; b--; 
}
```

接下來把 `edges` 用成本排
```cpp
sort(edges.begin(), edges.end()); 
```

接下來定義一些東西
```cpp
DSU dsu(N); 
ll total=0; // 總花費
int cnt=0; // 選了的邊數
```

然後依序看每一條邊，需不需要加
```cpp
for (auto [cost, a, b] : edges) {
    if (dsu.unite(a, b)) { // 還沒有連接過就會回傳 true 
        total+=cost; 
        cnt++; 
    }
}
```

然後判斷有沒有全部連接
```cpp
if (cnt==N-1) cout<<total<<'\n'; 
else cout<<"IMPOSSIBLE\n"; 
```

### 完整程式

```cpp=
#include <bits/stdc++.h>
using namespace std;

using ll=long long;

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

    bool unite(int a, int b) {
        a=find(a); b=find(b);
        if (a==b) return false;
        if (sz[a]<sz[b]) swap(a, b);
        parent[b]=a;
        sz[a]+=sz[b];
        return true;
    }
};

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    int N, M; cin>>N>>M;

    vector<array<ll, 3>> edges(M);
    for (auto &[cost, a, b] : edges) {
        cin>>a>>b>>cost;
        a--; b--;
    }

    sort(edges.begin(), edges.end());

    DSU dsu(N);
    ll total=0;
    int cnt=0;

    for (auto [cost, a, b] : edges) {
        if (dsu.unite(a, b)) {
            total+=cost;
            cnt++;
        }
    }

    if (cnt==N-1) cout<<total<<'\n';
    else cout<<"IMPOSSIBLE\n";

    return 0;
}
```