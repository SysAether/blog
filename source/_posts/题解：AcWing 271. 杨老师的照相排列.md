---
title: 题解：AcWing 271. 杨老师的照相排列
date: 2026-12-30 11:06:51
tags:
    - 动态规划
    - 线性DP
categories:
    - 题解
    - 蒟蒻的学习笔记
---

[原题链接](https://www.acwing.com/problem/content/description/273/)

非常容易想到暴力算法。用 DFS 从小到大循环填数，那么每个数字有两种决策：填到现有的某一行的末尾，或者新开一行。

<!-- more -->

接着由暴力去思考 DP。由于我们是从小到大填的，因此已经填过的数字一定比当前的要小，当前数字无论接到哪一行末尾都能保证单调性。因此我们只需要记录每一行有多少个数字就可以了。设 dp[a][b][c][d][e] 表示当前五排分别已经安排了 a,b,c,d,e 个人时且满足题目要求的方案数。

用数组 n 来存储每一排最大容量。设当前状态为 \(dp[a][b][c][d][e]\)，那么下一步可以选择将下一个数字填入某一排。

转移分为五种情况：

$$
\begin{gathered}
dp[a+1][b][c][d][e] \mathrel{+}= dp[a][b][c][d][e] \quad (a<n_1) \\
dp[a][b+1][c][d][e] \mathrel{+}= dp[a][b][c][d][e] \quad (b<n_2,\ b<a) \\
dp[a][b][c+1][d][e] \mathrel{+}= dp[a][b][c][d][e] \quad (c<n_3,\ c<b) \\
dp[a][b][c][d+1][e] \mathrel{+}= dp[a][b][c][d][e] \quad (d<n_4,\ d<c) \\
dp[a][b][c][d][e+1] \mathrel{+}= dp[a][b][c][d][e] \quad (e<n_5,\ e<d)
\end{gathered}
$$

看到 yxc 大佬写的是五重循环，这里写一个记忆化的版本：

```cpp
#include<bits/stdc++.h>
using namespace std;
using i64=long long;
using i128=__int128;
using pii=pair<int,int>;
const int MAXN=35;
const int MAXM=0;
const int MOD=1e9+7;
const int INF=0x3f3f3f3f;
i64 dp[MAXN][MAXN][MAXN][MAXN][MAXN];
int n[6];
void init(){
    for(int a=0;a<=n[1];++a){
        for(int b=0;b<=n[2];++b){
            for(int c=0;c<=n[3];++c){
                for(int d=0;d<=n[4];++d){
                    for(int e=0;e<=n[5];++e){
                        dp[a][b][c][d][e]=-1;
                    }
                }
            }
        }
    }
    return;
}
bool finish(int a,int b,int c,int d,int e){
    return a==n[1]&&b==n[2]&&c==n[3]&&d==n[4]&&e==n[5];
}
i64 dfs(int a,int b,int c,int d,int e){
    if(finish(a,b,c,d,e)) return 1;
    i64 &res=dp[a][b][c][d][e];
    if(res!=-1) return res;
    res=0;
    if(a<n[1]) res+=dfs(a+1,b,c,d,e);
    if(b<n[2]&&b<a) res+=dfs(a,b+1,c,d,e);
    if(c<n[3]&&c<b) res+=dfs(a,b,c+1,d,e);
    if(d<n[4]&&d<c) res+=dfs(a,b,c,d+1,e);
    if(e<n[5]&&e<d) res+=dfs(a,b,c,d,e+1);
    return res;
}
auto main(void)->int{
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int k;
    while(true){
        cin>>k;
        if(k==0) break;
        memset(n,0,sizeof(n));
        for(int i=1;i<=k;++i){
            cin>>n[i];
        }
        init();
        cout<<dfs(0,0,0,0,0)<<"\n";
    }
    return 0;
}
```


$$
\begin{aligned}
a &= b \\
c &= d \\
e &= f
\end{aligned}
$$

行内公式：\(a_i^2+b_i^2=c_i^2\)。

块级公式：

\[
\sum_{i=1}^{n} i = \frac{n(n+1)}{2}
\]