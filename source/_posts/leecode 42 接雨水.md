---
title: leecode 42 接雨水
date: 2026-11-29 00:00:00
permalink: 2026/11/29/算法题记录1129/
index_img: /2026/11/29/算法题记录1129/rainwatertrap.png
summary: LeetCode 42「接雨水」的双指针解法，每轮结算一端的积水量。
tags:
  - LeetCode
  - 数组
  - 双指针
  - Python
categories:
  - 算法题记录
---

## 题目描述

给定柱高数组 `height`，每根柱子宽度为 `1`，返回下雨后柱子之间能存下的水量。[LeetCode 42 · 接雨水](https://leetcode.cn/problems/trapping-rain-water/?envType=study-plan-v2&envId=top-100-liked)

<!-- more -->

### 输入样例

```text
height = [0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1]
```

### 输出样例

```text
6
```

## 解题思路

一格的积水量等于**两侧最高柱的较小值减去当前柱高**，计算左右最高值时都包含当前柱子。

使用**双指针**，让 `l`、`r` 从数组两端向中间移动。`l_max`、`r_max` 分别记录左右两侧已扫过的最高柱，每轮先处理已知最高柱较矮的一侧。

- `l_max <= r_max` 时处理左端。如果 `height[l] < l_max`，右侧已扫到的柱子足够高，这一格的水位就是 `l_max`。如果 `height[l] >= l_max`，这一格积水为 `0`。两种情况都可以先更新 `l_max`，再累加 `l_max - height[l]`，最后右移 `l`。
- `l_max > r_max` 时对称地处理右端，更新 `r_max`，累加 `r_max - height[r]` 后左移 `r`。

## 代码

```python
class Solution:
    def trap(self, height: list[int]) -> int:
        l, r = 0, len(height) - 1
        # 记录左右两侧已处理过的最高柱。
        l_max = r_max = 0
        res = 0

        # 两指针指向同一根柱子时，这根柱子仍需处理。
        while l <= r:
            if l_max <= r_max:
                # 先把当前柱子计入左侧最高值，再计算这一格的积水量。
                l_max = max(l_max, height[l])
                res += l_max - height[l]
                l += 1
            else:
                # 右端同理，结算当前格后左移右指针。
                r_max = max(r_max, height[r])
                res += r_max - height[r]
                r -= 1

        return res
```

**复杂度**　时间 `O(n)`，额外空间 `O(1)`。
