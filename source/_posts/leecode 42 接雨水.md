---
title: LeetCode 42 · 接雨水
date: 2026-11-29 00:00:00
permalink: 2026/11/29/算法题记录1129/
index_img: /2026/11/29/算法题记录1129/rainwatertrap.png
description: LeetCode 42「接雨水」的双指针解法。
summary: LeetCode 42「接雨水」的双指针解法。
tags:
  - LeetCode
  - 数组
  - 双指针
  - Python
categories:
  - 算法题记录
---

## 题目描述

给定 `n` 个非负整数表示每个宽度为 `1` 的柱子的高度图，计算按此排列的柱子，下雨之后能接多少雨水。[原题链接](https://leetcode.cn/problems/trapping-rain-water/?envType=study-plan-v2&envId=top-100-liked)

<!-- more -->

**示例 1：**

![示例 1](/2026/11/29/算法题记录1129/rainwatertrap.png)

> **输入：** `height = [0,1,0,2,1,0,1,3,2,1,2,1]`
> **输出：** `6`
> **解释：** 上面是由数组 `[0,1,0,2,1,0,1,3,2,1,2,1]` 表示的高度图，在这种情况下，可以接 6 个单位的雨水（蓝色部分表示雨水）。

**示例 2：**

> **输入：** `height = [4,2,0,3,2,5]`
> **输出：** `9`

**提示：**

- `n == height.length`
- `1 <= n <= 2 * 10^4`
- `0 <= height[i] <= 10^5`

## 解题思路（双指针）

按列来算最直接。第 `i` 列能接多少水，取决于它左右两侧最高柱里较矮的那一边：

$$\text{water}[i] = \min\!\big(\text{leftMax}[i],\; \text{rightMax}[i]\big) - \text{height}[i]$$

其中 `leftMax[i]` 和 `rightMax[i]` 都包含第 `i` 根柱子本身，这样差值一定 $\ge 0$，不用额外判断负数。

如果先把每一列的 `leftMax` 和 `rightMax` 都预处理存下来，需要额外开两个数组。换用**双指针**可以省掉这部分空间：让左指针 `l` 和右指针 `r` 分别从数组两端向中间靠拢，同时用 `l_max`、`r_max` 记录左右两侧已经扫过的最高柱高，每一步只结算当前短板所在的那一端：

- 若 `l_max <= r_max`，直接结算左指针 `l` 这一列的积水，随后 `l` 右移；
- 若 `l_max > r_max`，直接结算右指针 `r` 这一列的积水，随后 `r` 左移；
- 不断向中间收缩，直到 `l > r` 时全部列结算完毕。

双指针成立的关键在于，**不需要等中间区域扫完，就能确定较矮一端的水位上限**。

以左指针 `l` 为例：它左侧 `[0, l - 1]` 都已经扫过，但右侧 `[l + 1, r]` 还没扫完，所以我们并不知道 `rightMax[l]` 的精确值，只知道右侧已经出现过高度为 `r_max` 的柱子，因此必有：

$$\text{rightMax}[l] \ge r_{\max}$$

当 `l_max <= r_max` 时，就能推导出：

$$\text{rightMax}[l] \ge r_{\max} \ge l_{\max} \implies \min\!\big(l_{\max},\; \text{rightMax}[l]\big) = l_{\max}$$

中间未扫描的部分就算还有更高的柱子，也只会把右边拉得更高，不会改变最小值仍是 `l_max` 这一事实。所以此时可以放心结算 `l` 并右移。`l_max > r_max` 时完全对称，右侧 `r_max` 一定是短板，直接结算 `r` 并左移即可。

### 过程演示

{% raw %}
<div class="rw-viz" id="rw-viz-root">
  <div class="rw-bar-top">
    <div class="rw-preset-group" role="group" aria-label="切换样例">
      <button type="button" class="rw-preset-btn is-active" data-preset="0">示例 1</button>
      <button type="button" class="rw-preset-btn" data-preset="1">示例 2</button>
      <button type="button" class="rw-preset-btn" data-preset="2">[3,0,2,0,4]</button>
    </div>
    <div class="rw-stats">
      <span>l=<b class="is-left" data-field="l">0</b></span>
      <span>r=<b class="is-right" data-field="r">11</b></span>
      <span>l_max=<b class="is-left" data-field="lmax">0</b></span>
      <span>r_max=<b class="is-right" data-field="rmax">0</b></span>
      <span>res=<b class="is-water" data-field="res">0</b></span>
    </div>
  </div>

  <svg class="rw-svg" viewBox="0 0 680 264" role="img" aria-label="双指针接雨水演示"></svg>

  <div class="rw-narration" data-field="narration"></div>

  <div class="rw-controls">
    <div class="rw-btn-group">
      <button type="button" class="rw-btn" data-action="prev">上一步</button>
      <button type="button" class="rw-btn rw-btn-primary" data-action="play">播放</button>
      <button type="button" class="rw-btn" data-action="next">下一步</button>
      <button type="button" class="rw-btn" data-action="reset">重置</button>
    </div>
    <div class="rw-scrubber">
      <input type="range" min="0" max="12" value="0" data-field="range" aria-label="步骤进度" />
      <span class="rw-step-counter" data-field="counter">0 / 12</span>
    </div>
  </div>
</div>

<style>
.rw-viz {
  --rw-border: var(--line-color, #e5e7eb);
  --rw-text: var(--post-text-color, #1e293b);
  --rw-muted: var(--sec-text-color, #64748b);
  --rw-left: #059669;
  --rw-right: #d97706;
  --rw-water: #0284c7;
  --rw-bar-pending: #cbd5e1;
  --rw-bar-done: #475569;
  --rw-bar-active: #1d4ed8;
  --rw-grid: rgba(100, 116, 139, 0.16);
  margin: 14px 0 24px;
}
[data-user-color-scheme="dark"] .rw-viz {
  --rw-left: #34d399;
  --rw-right: #fbbf24;
  --rw-water: #38bdf8;
  --rw-bar-pending: #3b4758;
  --rw-bar-done: #94a3b8;
  --rw-bar-active: #60a5fa;
  --rw-grid: rgba(148, 163, 184, 0.16);
}
.rw-bar-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 10px 16px;
  margin-bottom: 10px;
}
.rw-preset-group {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}
.rw-preset-btn {
  appearance: none;
  border: 1px solid var(--rw-border);
  background: transparent;
  color: var(--rw-muted);
  border-radius: 6px;
  padding: 3px 10px;
  font-size: 0.8rem;
  cursor: pointer;
  transition: all 0.15s ease;
}
.rw-preset-btn:hover {
  color: var(--rw-text);
  border-color: var(--rw-water);
}
.rw-preset-btn.is-active {
  background: var(--rw-water);
  border-color: var(--rw-water);
  color: #fff;
}
.rw-stats {
  display: flex;
  flex-wrap: wrap;
  gap: 12px;
  font-size: 0.86rem;
  font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  font-variant-numeric: tabular-nums;
  color: var(--rw-muted);
}
.rw-stats b { font-weight: 700; }
.rw-stats .is-left { color: var(--rw-left); }
.rw-stats .is-right { color: var(--rw-right); }
.rw-stats .is-water { color: var(--rw-water); }

.rw-svg {
  display: block;
  width: 100%;
  height: auto;
  user-select: none;
}
.rw-narration {
  margin-top: 8px;
  padding: 6px 0 6px 12px;
  border-left: 2px solid var(--rw-water);
  color: var(--rw-text);
  font-size: 0.88rem;
  line-height: 1.65;
  min-height: 2.2em;
}
.rw-narration code {
  font-size: 0.84rem;
  padding: 1px 4px;
  border-radius: 4px;
  background: var(--inlinecode-bg-color, rgba(148, 163, 184, 0.2));
}
.rw-controls {
  display: flex;
  align-items: center;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: 10px;
  margin-top: 10px;
}
.rw-btn-group {
  display: flex;
  flex-wrap: wrap;
  gap: 6px;
}
.rw-btn {
  appearance: none;
  border: 1px solid var(--rw-border);
  background: transparent;
  color: var(--rw-text);
  border-radius: 6px;
  padding: 5px 12px;
  font-size: 0.83rem;
  cursor: pointer;
  transition: all 0.15s ease;
}
.rw-btn:hover:not(:disabled) {
  background: var(--button-hover-bg-color, rgba(148, 163, 184, 0.14));
}
.rw-btn:disabled {
  opacity: 0.4;
  cursor: not-allowed;
}
.rw-btn-primary {
  background: var(--rw-water);
  border-color: var(--rw-water);
  color: #fff;
}
.rw-btn-primary:hover:not(:disabled) {
  filter: brightness(1.06);
  background: var(--rw-water);
}
.rw-scrubber {
  display: flex;
  align-items: center;
  gap: 8px;
  flex: 1 1 160px;
  justify-content: flex-end;
}
.rw-scrubber input[type="range"] {
  flex: 1 1 110px;
  max-width: 200px;
  accent-color: var(--rw-water);
  cursor: pointer;
}
.rw-step-counter {
  font-size: 0.82rem;
  font-variant-numeric: tabular-nums;
  font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
  color: var(--rw-muted);
  min-width: 50px;
  text-align: right;
}
</style>

<script>
(function () {
  var root = document.getElementById('rw-viz-root');
  if (!root) return;

  var PRESETS = [
    [0, 1, 0, 2, 1, 0, 1, 3, 2, 1, 2, 1],
    [4, 2, 0, 3, 2, 5],
    [3, 0, 2, 0, 4]
  ];

  var svg = root.querySelector('.rw-svg');
  var presetBtns = root.querySelectorAll('.rw-preset-btn');
  var prevBtn = root.querySelector('[data-action="prev"]');
  var nextBtn = root.querySelector('[data-action="next"]');
  var playBtn = root.querySelector('[data-action="play"]');
  var resetBtn = root.querySelector('[data-action="reset"]');
  var rangeInput = root.querySelector('[data-field="range"]');
  var counterEl = root.querySelector('[data-field="counter"]');
  var narrationEl = root.querySelector('[data-field="narration"]');
  var fieldL = root.querySelector('[data-field="l"]');
  var fieldR = root.querySelector('[data-field="r"]');
  var fieldLmax = root.querySelector('[data-field="lmax"]');
  var fieldRmax = root.querySelector('[data-field="rmax"]');
  var fieldRes = root.querySelector('[data-field="res"]');

  var SVG_NS = 'http://www.w3.org/2000/svg';
  var frames = [];
  var currentStep = 0;
  var timer = null;

  function buildFrames(heights) {
    var n = heights.length;
    var water = new Array(n).fill(0);
    var settled = new Array(n).fill(false);
    var l = 0;
    var r = n - 1;
    var lMax = 0;
    var rMax = 0;
    var res = 0;

    var list = [{
      heights: heights,
      l: l,
      r: r,
      lMax: lMax,
      rMax: rMax,
      res: res,
      water: water.slice(),
      settled: settled.slice(),
      activeIdx: -1,
      delta: 0,
      done: false,
      narration: '初始：<code>l = 0</code>，<code>r = ' + (n - 1) + '</code>，<code>l_max = r_max = 0</code>。'
    }];

    while (l <= r) {
      var prevLmax = lMax;
      var prevRmax = rMax;
      if (lMax <= rMax) {
        var idx = l;
        lMax = Math.max(lMax, heights[idx]);
        var delta = lMax - heights[idx];
        res += delta;
        water[idx] = delta;
        settled[idx] = true;
        l += 1;
        list.push({
          heights: heights,
          l: l,
          r: r,
          lMax: lMax,
          rMax: rMax,
          res: res,
          water: water.slice(),
          settled: settled.slice(),
          activeIdx: idx,
          delta: delta,
          done: l > r,
          narration: '<code>l_max (' + prevLmax + ') &lt;= r_max (' + prevRmax + ')</code>，结算左端 <code>' + idx + '</code>：<code>l_max = ' + lMax + '</code>，新增 <code>' + lMax + ' - ' + heights[idx] + ' = ' + delta + '</code>，<code>l</code> 移至 <code>' + l + '</code>。' + (l > r ? ' 结束，总积水 <code>' + res + '</code>。' : '')
        });
      } else {
        var rIdx = r;
        rMax = Math.max(rMax, heights[rIdx]);
        var rDelta = rMax - heights[rIdx];
        res += rDelta;
        water[rIdx] = rDelta;
        settled[rIdx] = true;
        r -= 1;
        list.push({
          heights: heights,
          l: l,
          r: r,
          lMax: lMax,
          rMax: rMax,
          res: res,
          water: water.slice(),
          settled: settled.slice(),
          activeIdx: rIdx,
          delta: rDelta,
          done: l > r,
          narration: '<code>l_max (' + prevLmax + ') &gt; r_max (' + prevRmax + ')</code>，结算右端 <code>' + rIdx + '</code>：<code>r_max = ' + rMax + '</code>，新增 <code>' + rMax + ' - ' + heights[rIdx] + ' = ' + rDelta + '</code>，<code>r</code> 移至 <code>' + r + '</code>。' + (l > r ? ' 结束，总积水 <code>' + res + '</code>。' : '')
        });
      }
    }
    return list;
  }

  function el(tag, attrs, text) {
    var node = document.createElementNS(SVG_NS, tag);
    if (attrs) {
      Object.keys(attrs).forEach(function (k) {
        node.setAttribute(k, String(attrs[k]));
      });
    }
    if (text !== undefined && text !== null) {
      node.textContent = String(text);
    }
    return node;
  }

  function render() {
    var f = frames[currentStep];
    var heights = f.heights;
    var n = heights.length;
    var maxH = Math.max.apply(null, heights.concat([1]));

    fieldL.textContent = f.done ? '-' : String(f.l);
    fieldR.textContent = f.done ? '-' : String(f.r);
    fieldLmax.textContent = String(f.lMax);
    fieldRmax.textContent = String(f.rMax);
    fieldRes.textContent = String(f.res);
    narrationEl.innerHTML = f.narration;

    rangeInput.max = String(frames.length - 1);
    rangeInput.value = String(currentStep);
    counterEl.textContent = currentStep + ' / ' + (frames.length - 1);
    prevBtn.disabled = currentStep === 0;
    nextBtn.disabled = currentStep === frames.length - 1;

    while (svg.firstChild) svg.removeChild(svg.firstChild);

    var W = 680;
    var H = 264;
    var padL = 36;
    var padR = 16;
    var padT = 24;
    var padB = 52;
    var plotW = W - padL - padR;
    var plotH = H - padT - padB;
    var baseY = padT + plotH;

    var defs = el('defs');
    var gradOld = el('linearGradient', { id: 'rwWaterOld', x1: '0', y1: '0', x2: '0', y2: '1' });
    gradOld.appendChild(el('stop', { offset: '0%', 'stop-color': '#38bdf8', 'stop-opacity': '0.5' }));
    gradOld.appendChild(el('stop', { offset: '100%', 'stop-color': '#0284c7', 'stop-opacity': '0.3' }));
    var gradNew = el('linearGradient', { id: 'rwWaterNew', x1: '0', y1: '0', x2: '0', y2: '1' });
    gradNew.appendChild(el('stop', { offset: '0%', 'stop-color': '#38bdf8', 'stop-opacity': '0.9' }));
    gradNew.appendChild(el('stop', { offset: '100%', 'stop-color': '#0284c7', 'stop-opacity': '0.6' }));
    defs.appendChild(gradOld);
    defs.appendChild(gradNew);
    svg.appendChild(defs);

    function yOf(val) {
      return baseY - (val / maxH) * plotH;
    }

    for (var tick = 0; tick <= maxH; tick++) {
      var gy = yOf(tick);
      svg.appendChild(el('line', {
        x1: padL, y1: gy, x2: W - padR, y2: gy,
        stroke: 'var(--rw-grid)',
        'stroke-width': tick === 0 ? 1.5 : 1
      }));
      svg.appendChild(el('text', {
        x: padL - 8, y: gy + 4,
        'text-anchor': 'end',
        fill: 'var(--rw-muted)',
        'font-size': 11,
        'font-family': 'ui-monospace, SFMono-Regular, Menlo, Consolas, monospace'
      }, tick));
    }

    var slotW = plotW / n;
    var gap = Math.max(4, Math.min(12, slotW * 0.2));
    var barW = Math.max(12, slotW - gap);

    for (var i = 0; i < n; i++) {
      var x = padL + i * slotW + (slotW - barW) / 2;
      var cx = x + barW / 2;
      var h = heights[i];
      var wVal = f.water[i];
      var barTop = yOf(h);
      var barH = baseY - barTop;
      var isActive = i === f.activeIdx;
      var isSettled = f.settled[i];

      if (wVal > 0) {
        var waterTop = yOf(h + wVal);
        var waterH = barTop - waterTop;
        svg.appendChild(el('rect', {
          x: x, y: waterTop, width: barW, height: waterH, rx: 2,
          fill: isActive ? 'url(#rwWaterNew)' : 'url(#rwWaterOld)',
          stroke: isActive ? 'var(--rw-water)' : 'rgba(2, 132, 199, 0.35)',
          'stroke-width': isActive ? 1.5 : 1
        }));
        if (isActive) {
          svg.appendChild(el('text', {
            x: cx, y: waterTop - 5,
            'text-anchor': 'middle',
            fill: 'var(--rw-water)',
            'font-size': 12,
            'font-weight': 700,
            'font-family': 'ui-monospace, SFMono-Regular, Menlo, Consolas, monospace'
          }, '+' + wVal));
        }
      }

      if (barH > 0) {
        svg.appendChild(el('rect', {
          x: x, y: barTop, width: barW, height: barH, rx: 3,
          fill: isActive ? 'var(--rw-bar-active)' : (isSettled ? 'var(--rw-bar-done)' : 'var(--rw-bar-pending)')
        }));
      }

      if (isActive && wVal === 0) {
        svg.appendChild(el('text', {
          x: cx, y: barTop - 5,
          'text-anchor': 'middle',
          fill: 'var(--rw-bar-active)',
          'font-size': 11,
          'font-weight': 700,
          'font-family': 'ui-monospace, SFMono-Regular, Menlo, Consolas, monospace'
        }, '+0'));
      }

      svg.appendChild(el('text', {
        x: cx, y: baseY + 15,
        'text-anchor': 'middle',
        fill: isActive ? 'var(--rw-text)' : 'var(--rw-muted)',
        'font-size': 11,
        'font-weight': isActive ? 700 : 400,
        'font-family': 'ui-monospace, SFMono-Regular, Menlo, Consolas, monospace'
      }, i));
    }

    if (f.lMax > 0) {
      var ly = yOf(f.lMax);
      var lEndIdx = Math.min(n - 1, Math.max(0, f.l));
      var lx2 = f.done ? W - padR : padL + (lEndIdx + 0.5) * slotW;
      svg.appendChild(el('line', {
        x1: padL, y1: ly, x2: Math.max(padL + 60, lx2), y2: ly,
        stroke: 'var(--rw-left)',
        'stroke-width': 1.8,
        'stroke-dasharray': '5 4'
      }));
      var lTag = el('g');
      lTag.appendChild(el('rect', {
        x: padL + 4, y: ly - 17, width: 62, height: 15, rx: 4,
        fill: 'var(--rw-left)'
      }));
      lTag.appendChild(el('text', {
        x: padL + 35, y: ly - 6,
        'text-anchor': 'middle',
        fill: '#fff',
        'font-size': 10,
        'font-weight': 700,
        'font-family': 'ui-monospace, SFMono-Regular, Menlo, Consolas, monospace'
      }, 'l_max=' + f.lMax));
      svg.appendChild(lTag);
    }

    if (f.rMax > 0) {
      var ry = yOf(f.rMax);
      var rStartIdx = Math.max(0, Math.min(n - 1, f.r));
      var rx1 = f.done ? padL : padL + (rStartIdx + 0.5) * slotW;
      svg.appendChild(el('line', {
        x1: Math.min(W - padR - 60, rx1), y1: ry, x2: W - padR, y2: ry,
        stroke: 'var(--rw-right)',
        'stroke-width': 1.8,
        'stroke-dasharray': '5 4'
      }));
      var rTag = el('g');
      var rTagY = (f.lMax === f.rMax && f.lMax > 0) ? ry + 4 : ry - 17;
      rTag.appendChild(el('rect', {
        x: W - padR - 66, y: rTagY, width: 62, height: 15, rx: 4,
        fill: 'var(--rw-right)'
      }));
      rTag.appendChild(el('text', {
        x: W - padR - 35, y: rTagY + 11,
        'text-anchor': 'middle',
        fill: '#fff',
        'font-size': 10,
        'font-weight': 700,
        'font-family': 'ui-monospace, SFMono-Regular, Menlo, Consolas, monospace'
      }, 'r_max=' + f.rMax));
      svg.appendChild(rTag);
    }

    function drawPointer(idx, label, color) {
      var cx = padL + (idx + 0.5) * slotW;
      var w = label.length > 2 ? 34 : 20;
      var g = el('g');
      g.appendChild(el('rect', {
        x: cx - w / 2, y: baseY + 24, width: w, height: 19, rx: 5,
        fill: color
      }));
      g.appendChild(el('text', {
        x: cx, y: baseY + 37,
        'text-anchor': 'middle',
        fill: '#fff',
        'font-size': 11,
        'font-weight': 700,
        'font-family': 'ui-monospace, SFMono-Regular, Menlo, Consolas, monospace'
      }, label));
      svg.appendChild(g);
    }

    if (!f.done) {
      if (f.l === f.r) {
        drawPointer(f.l, 'l=r', 'var(--rw-water)');
      } else {
        drawPointer(f.l, 'l', 'var(--rw-left)');
        drawPointer(f.r, 'r', 'var(--rw-right)');
      }
    }
  }

  function stopPlay() {
    if (timer) {
      clearInterval(timer);
      timer = null;
    }
    playBtn.textContent = '播放';
  }

  function startPlay() {
    if (currentStep >= frames.length - 1) {
      currentStep = 0;
      render();
    }
    playBtn.textContent = '暂停';
    timer = setInterval(function () {
      if (currentStep < frames.length - 1) {
        currentStep += 1;
        render();
      } else {
        stopPlay();
      }
    }, 850);
  }

  function loadPreset(index) {
    stopPlay();
    presetBtns.forEach(function (btn, i) {
      btn.classList.toggle('is-active', i === index);
    });
    frames = buildFrames(PRESETS[index]);
    currentStep = 0;
    render();
  }

  presetBtns.forEach(function (btn) {
    btn.addEventListener('click', function () {
      loadPreset(Number(btn.getAttribute('data-preset')));
    });
  });

  prevBtn.addEventListener('click', function () {
    stopPlay();
    if (currentStep > 0) {
      currentStep -= 1;
      render();
    }
  });

  nextBtn.addEventListener('click', function () {
    stopPlay();
    if (currentStep < frames.length - 1) {
      currentStep += 1;
      render();
    }
  });

  playBtn.addEventListener('click', function () {
    if (timer) stopPlay();
    else startPlay();
  });

  resetBtn.addEventListener('click', function () {
    stopPlay();
    currentStep = 0;
    render();
  });

  rangeInput.addEventListener('input', function () {
    stopPlay();
    currentStep = Number(rangeInput.value);
    render();
  });

  loadPreset(0);
})();
</script>
{% endraw %}

## 代码

```python
def trap(height: list[int]) -> int:
    # 左右双指针，分别从数组两端向中间收缩
    l, r = 0, len(height) - 1
    # l_max 记录 [0, l) 区间内的最大柱高，r_max 记录 (r, n - 1] 区间内的最大柱高
    l_max = r_max = 0
    # 累计能接到的雨水总量
    res = 0

    # 当 l == r 时，重合位置的最后一根柱子尚未结算，因此循环条件必须用 <=
    while l <= r:
        if l_max <= r_max:
            # 此时右侧实际最高值 rightMax[l] >= r_max >= l_max，
            # 所以第 l 列的水位上限一定由左侧 l_max 决定，可以直接结算左端
            # 先更新 l_max，确保包含当前柱子 height[l]：
            # 若当前柱子更高，l_max - height[l] 恰好为 0，省去额外的负数判断
            l_max = max(l_max, height[l])
            res += l_max - height[l]
            # 左端这一列已结算完毕，左指针右移
            l += 1
        else:
            # 对称情况：此时左侧实际最高值 leftMax[r] >= l_max > r_max，
            # 第 r 列的水位上限一定由右侧 r_max 决定，可以直接结算右端
            r_max = max(r_max, height[r])
            res += r_max - height[r]
            # 右端这一列已结算完毕，右指针左移
            r -= 1

    return res
```
