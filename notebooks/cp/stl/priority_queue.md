---
title: Priority Queue
description: Priority Queue 寫法
date: 2026-11-30
tags: stl
difficulty: 2
---

`priority_queue` 每次都會從所有的值中取出優先順序最高的那一個，預設情況下， `int` 會是數值最大的那一個。 

for ex. 現在 `priority_queue` 中有 $1, 5, 3$ 三個數，預設情況下取得的就是 $5$ ，因為其值最大

## 宣告

```cpp
priority_queue<int> pq; 
```

最小值優先 
```cpp
priority_queue<int, vector<int>, greater<int>> pq; 
```

## 基礎運算

新增一個元素，時間攤銷 $O(\log N)$
```cpp
pq.push(x); 
```

取得最高優先的值，時間 $O(1)$
```cpp
int x=pq.top(); 
```

移除最高優先的元素，時間 $O(\log N)$
```cpp
pq.pop(); 
```

取得 `pq` 的大小，時間 $O(1)$
```cpp
int sz=pq.size(); 
```

`pq` 是否為空，時間 $O(1)$
```cpp
bool e=pq.empty(); 
```

## 注意

- `top()` 及 `pop()` 使用需要確定 `!pq.empty()`
- `pop()` 不會取值，只會移除