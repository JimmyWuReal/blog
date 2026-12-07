---
title: String 
description: 字串基礎用法
date: 2026-12-07
difficulty: 1 
---

字串是由字元 ( [char](./char.md) ) 組成，用法和 `vector<char>` 十分相近，字串由雙引號包起來表示 (`"`)

## 宣告

```cpp
string s; 

string s="abc123"; 

string s(10, 'a'); // "aaaaaaaaaa"
```

輸入到空白或換行
```cpp
cin>>s; 
```

輸入到一行結尾
```cpp
getline(cin, s); 
```

更多輸入可以看 [輸入](../basics/input.md)

> 注意：
> 如果先 `cin` 再用 `getline` 有可能最後的換行符號 `\n` 會被輸入，要在 `getline` 前 `cin.ignore();`

## 基礎運算

取第 $i$ 個字元， $O(1)$
```cpp
char c=s[i]; 
```

最後一個字元， $O(1)$
```cpp
char c=s.back(); 
```

字串長度， $O(1)$
```cpp
int sz=(int)s.size(); 
```

字串是否為空， $O(1)$
```cpp
bool e=s.empty(); 
```

取得一段，從第 $i$ 個字元取 $x$ 個， $O(x)$  
// TODO: 我要寫一篇 substr 
```cpp
string k=s.substr(i, x); 
```


尋找，找不到回傳 `string::npos`， 最慢 $O(|s| \cdot |t|)$ 
```cpp
string s="ABC"; 
string t="BC"; 

size_t p=s.find(t); 
// 找不到 p=string::npos
```

## 迴圈

重複每個字元
```cpp
for (char c : s) {
    // ... 
}
```

## 演算法

反轉， $O(N)$
```cpp
reverse(s.begin(), s.end()); 
```

轉換成為 `int` / `long long`
```cpp
int x=stoi(s); 
long long y=stoll(s); 
```

將數字轉為 `string` 
```cpp
string s=to_string(x); 
```

## 注意

- 如果寫 `s=s+c` 會複製整個字串，是 $O(N)$ ，用 `s+=c` 會是均攤 $O(1)$