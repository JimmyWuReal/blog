---
title: BFS 
description: 廣度優先搜尋、無權重圖最短路徑
date: 2026-12-03
tags: [graph, traversal, shortest-path]
pre: queue
difficulty: 3
---

BFS，廣度優先搜尋，是一個遍歷一個有邊圖的方法

也可以找無權重圖的最短路徑

## 概念

從起點開始，一層一層地往外走，依序走距離 $1$ 的點，距離 $2$ 的點

以下圖為例，要從 $Start$ 走到 $End$

![image1](./images/bfs-1.png)

一開始我們走到 $Start$ 旁邊所有的點，也就是距離為 $1$ 的

![image2](./images/bfs-2.png)

接下來走訪他們的連接的點，同時沒有看過的，也就是距離 $2$ 的

![image3](./images/bfs-3.png)

最後走到距離為 $4$ 的點，會發現走到 $End$ 了，便知道有路可以從 $Start$ 到 $End$ 而且最短距離為 $4$

## 程式寫法

### 題目

有 $N$ 個點、 $M$ 條邊

$N$ 個點編號為 $0, 1, 2, ... ,N-1$，由 $M$ 條邊連接

第一行輸入兩個數 $N, M$

接下來 $M$ 行各有兩個數 $a, b$ 代表編號 $a$ 的點和編號 $b$ 的點連接

第三行輸入兩個數 $s, t$ 分別是起點和終點

輸出一個數，從 $s$ 點到 $t$ 點最短距離，到不了輸出 $Impossible$

### 程式

```cpp=
#include <bits/stdc++.h>
using namespace std; 

int main() {
    ios::sync_with_stdio(false); 
    cin.tie(nullptr); 

    // 輸入

    int N, M; cin>>N>>M; 
    vector<vector<int>> adj(N); 

    for (int i=0; i<M; i++) {
        int a, b; cin>>a>>b; 
        adj[a].push_back(b); 
        adj[b].push_back(a); 
    } 
    
    int s, t; cin>>s>>t; 

    // 那個點有沒有看過
    vector<bool> vis(N, false); 

    queue<int> q; 
    q.push(s); 

    vis[s]=true; 

    // 距離
    int dis=0; 

    while (!q.empty()) {
        dis++; 

        // 下一輪要走的點，另外存距離才沒有錯
        queue<int> temp; 

        while (!q.empty()) {
            int cur=q.front(); 
            q.pop(); 

            for (int x : adj[cur]) {
                if (x==t) {
                    cout<<dis<<'\n'; 
                    return 0; 
                }

                if (!vis[x]) {
                    vis[x]=true; 
                    temp.push(x); 
                }
            }
        }

        q=temp; 
    }

    cout<<"Impossible\n";
    return 0;  
}
```

## 例題

來自 [CSES - Labyrinth](https://cses.fi/problemset/task/1193)

### 題目

你有個迷宮的地圖，你要找出從起點到終點的路徑，你可以往上、下、左、右走

### 輸入

第一行有兩個數 $N, M$ 分別是迷宮長度和寬度

接下來有 $N$ 行 $M$ 個字元表示迷宮，每個字元皆是 `.` (地板) `#` (牆壁) `A` (起點) `B` (終點) 之一

### 輸出

輸出 `YES` 如果有解，`NO` 如果沒有

如果有的話，輸出路徑長，以及一個字串表達路徑，以 `UDRL` 表示上下左右，任何最短路徑皆可以

### 範圍

$1 \le N, M \le 1000$

### 範例

輸入: 
```
5 8
########
#.A#...#
#.##.#B#
#......#
########
```

輸出: 
```
YES
9
LDDRRRRRU
```

### 程式

就是 BFS 只需要多紀錄是從哪一個位置來的就好

```cpp=
#include <bits/stdc++.h>
using namespace std;

int main() {
    ios::sync_with_stdio(false);
    cin.tie(nullptr);

    // 輸入
    int N, M; cin>>N>>M;
    vector<string> grid(N);
    pair<int, int> s, t;

    for (int i=0; i<N; i++) {
        cin>>grid[i];
        for (int j=0; j<M; j++) {
            if (grid[i][j]=='A') s={i, j};
            if (grid[i][j]=='B') t={i, j};
        }
    }

    // 移動方向
    int dr[]={-1, 1, 0, 0};
    int dc[]={0, 0, 1, -1};
    string move="UDRL";

    // 來向
    vector<vector<int>> from(N, vector<int>(M, -1));
    queue<pair<int, int>> q;
    q.push(s);
    from[s.first][s.second]=4;

    while (!q.empty()) {
        auto [r, c]=q.front();
        q.pop();

        if (r==t.first && c==t.second) break;

        for (int d=0; d<4; d++) {
            int nr=r+dr[d], nc=c+dc[d];
            if (nr<0 || nr>=N || nc<0 || nc>=M) continue;
            if (grid[nr][nc]=='#' || from[nr][nc]!=-1) continue;

            from[nr][nc]=d;
            q.push({nr, nc});
        }
    }

    auto [r, c]=t;
    if (from[r][c]==-1) {
        cout<<"NO\n";
        return 0;
    }

    // 建立路線
    string path;
    while (r!=s.first || c!=s.second) {
        int d=from[r][c];
        path+=move[d];
        r-=dr[d];
        c-=dc[d];
    }

    reverse(path.begin(), path.end());
    cout<<"YES\n"<<path.size()<<'\n'<<path<<'\n';
    return 0;
}
```