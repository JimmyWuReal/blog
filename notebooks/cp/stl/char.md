---
title: Char
description: 字元基礎用法
date: 2026-12-07
difficulty: 1 
---

字元包含數字 (`1`, `3`...) 文字 (`a`, `b`...) 符號 (`$`, `@`...) 等，用單引號 (`'`) 包起來表示 

實際上他是一個很短的數字，字元的 ASCII 編碼，每個字元都對應一個數字，舉例來講 `'a'` 的編號是 `97`

## ASCII 範圍

- `'0'` ~ `'9'`: 48~57
- `'A'` ~ `'Z'`: 65~90
- `'a'` ~ `'z'`: 97~122

都是照順序的，所以可以做一些轉換: 

`char` to `int`
```cpp 
int d=c-'0'; 
```

`int` to `char`
```cpp
char c='0'+d; 
```

大寫轉小寫
```cpp
char x=c-'A'+'a';
```

## `<cctype>` 函式

是不是數字
```cpp
bool d=isdigit(c); 
```

是不是字母
```cpp
bool a=isalpha(c); 
```

是不是大寫字母
```cpp
bool up=isupper(c); 
```

是不是小寫字母
```cpp
bool lo=islower(c); 
```

是不是空白 (包含 `\n` `\t`)
```cpp
bool s=isspace(c); 
```

變成大寫
```cpp
c=toupper(c); 
```

變小寫
```cpp
c=tolower(c); 
```

> 注意：`tolower()` 和 `toupper()` 回傳 `int` ，要寫 `(char)tolower(c)`