# cp-cpk-calculator2
<!-- ... existing code ... -->
      function updateSpecHelper() {
        const lsl = parseFloat(elLsl.value);
        const usl = parseFloat(elUsl.value);
        if (Number.isFinite(lsl) && Number.isFinite(usl)) {
          const mid = (lsl + usl) / 2;
          if (!targetManuallyEdited) {
            elTarget.value = mid.toFixed(3).replace(/\.?0+$/, '');
          }
          const target = parseFloat(elTarget.value);
          const width = usl - lsl;
          const isAsymmetric = Number.isFinite(target) && Math.abs(target - mid) > 1e-9;
          const asymNote = isAsymmetric ? ' · 비대칭 목표 적용됨' : ' · LSL ≤ 목표 ≤ USL';
          elSpecWidth.parentElement.innerHTML = `허용 공차 폭: <strong class="font-mono text-light-on-surface tabular-nums" id="spec-width-display">${width > 0 ? width.toFixed(3) : '오류'}</strong>${asymNote}`;
        }
      }

      function calculateStats(values, lsl, target, usl) {
        const n = values.length;
        const mean = values.reduce((acc, v) => acc + v, 0) / n;
        const variance = values.reduce((acc, v) => acc + Math.pow(v - mean, 2), 0) / (n - 1);
        const std = Math.sqrt(variance);

        // 1. 표준편차 s = 0 (모든 측정값 동일) 예외 처리
        const isZeroStd = std < 1e-12;
        const cp = isZeroStd ? Infinity : (usl - lsl) / (6 * std);
        const cpu = isZeroStd ? (mean <= usl ? Infinity : -Infinity) : (usl - mean) / (3 * std);
        const cpl = isZeroStd ? (mean >= lsl ? Infinity : -Infinity) : (mean - lsl) / (3 * std);
        const cpk = Math.min(cpu, cpl);

        // 2. 치우침도(k): 비대칭 공차 입력 시에도 사용자가 설정한 Target 기준으로 정밀 산출
        const mid = (usl + lsl) / 2;
        const refCenter = Number.isFinite(target) ? target : mid;
        const halfTol = Math.min(usl - refCenter, refCenter - lsl) > 0
          ? (mean >= refCenter ? (usl - refCenter) : (refCenter - lsl))
          : (usl - lsl) / 2;
        const k = halfTol > 0 ? Math.abs(refCenter - mean) / halfTol : 0;

        // 3. JavaScript 부동소수점(Floating-Point) 경계값 판정 오차 보정 (EPS = 1e-12)
        const EPS = 1e-12;
        let okCount = 0;
        let ngCount = 0;
        const rows = values.map((val, idx) => {
          const isLow = val < lsl - EPS;
          const isHigh = val > usl + EPS;
          const isNg = isLow || isHigh;
          if (isNg) ngCount++;
          else okCount++;
          return {
            no: idx + 1,
            value: val,
            diff: val - target,
            isNg,
            reason: isLow ? '하한 미달' : isHigh ? '상한 초과' : ''
          };
        });

        return { n, mean, std, isZeroStd, cp, cpk, k, okCount, ngCount, rows, lsl, target, usl };
      }

      function formatCapability(val) {
        if (!Number.isFinite(val)) {
          return val > 0 ? '∞' : '-∞';
        }
        return val.toFixed(2);
      }

      function getGradeInfo(stats) {
        const { cpk, cp, mean, lsl, usl, ngCount, isZeroStd } = stats;
        const mid = (lsl + usl) / 2;
        const shiftDir = mean > mid ? '상한(USL)' : '하한(LSL)';
        const cpStr = isZeroStd ? '∞(산포없음)' : cp.toFixed(2);
        const cpkStr = isZeroStd ? (ngCount === 0 ? '∞(산포없음)' : '-∞') : cpk.toFixed(2);

        if (cpk >= 1.67 && ngCount === 0) {
          return {
            grade: 'A등급',
            badgeText: '매우 우수',
            headline: '매우 우수 (A등급) | 공정이 매우 안정적입니다.',
            comment: isZeroStd
              ? '모든 측정값이 규격 내에서 오차 없이 완벽하게 일치합니다(표준편차 s = 0). 측정기 분해능 및 현재 공정 조건을 유지하세요.'
              : `산포(Cp ${cpStr})와 중심 일치(Cpk ${cpkStr}) 모두 이상적입니다. 현재 공정 조건을 그대로 유지하세요.`,
            bannerClass: 'bg-info-container border-info/30 text-on-info-container',
            iconWrapClass: 'bg-info text-on-info',
            badgeClass: 'bg-info text-on-info',
            kpiBadgeClass: 'bg-info-container text-on-info-container',
            icon: 'verified'
          };
        }
        if (cpk >= 1.33 && ngCount === 0) {
          return {
            grade: 'B등급',
            badgeText: '양호 / 적합',
            headline: '양호 / 적합 (B등급) | 양산 기준을 충족합니다.',
            comment: `안정적인 공정 능력(Cpk ${cpkStr})을 확보했습니다. 주기적인 샘플링 검사로 현재 수준을 관리하세요.`,
            bannerClass: 'bg-success-container border-success/30 text-on-success-container',
            iconWrapClass: 'bg-success text-on-success',
            badgeClass: 'bg-success text-on-success',
            kpiBadgeClass: 'bg-success-container text-on-success-container',
            icon: 'check_circle'
          };
        }
        if (cpk >= 1.00 && ngCount === 0) {
          const shiftNote = cp >= 1.33
            ? `산포(Cp ${cpStr})는 양호하나 평균이 ${shiftDir} 쪽으로 치우쳐 있습니다. 공구 오프셋(Offset) 조정을 권장합니다.`
            : `산포가 다소 넓어(Cp ${cpStr}) 규격 이탈 위험이 있습니다. 설비 진동 및 작업 조건 점검이 필요합니다.`;
          return {
            grade: 'C등급',
            badgeText: '주의 / 관리 필요',
            headline: '주의 / 관리 필요 (C등급) | 규격 이탈 위험이 있어 보정이 필요합니다.',
            comment: shiftNote,
            bannerClass: 'bg-warning-container border-warning/30 text-on-warning-container',
            iconWrapClass: 'bg-warning text-on-warning',
            badgeClass: 'bg-warning text-on-warning',
            kpiBadgeClass: 'bg-warning-container text-on-warning-container',
            icon: 'warning'
          };
        }

        const reasonNote = cp >= 1.33
          ? `산포(Cp = ${cpStr})는 양호하나 평균이 ${shiftDir} 쪽으로 크게 치우쳐 있습니다. 즉시 공구 오프셋(Offset)을 목표값(${stats.target.toFixed(2)}) 방향으로 보정하세요.`
          : `측정값의 흔들림(산포, Cp = ${cpStr}) 자체가 규격 폭보다 큽니다. 설비 정밀도 점검 및 불량품 전수 선별이 필요합니다.`;

        return {
          grade: 'D등급',
          badgeText: '부적합',
          headline: '부적합 / 불량 발생 (D등급) | 즉시 공정 개선 및 전수검사가 필요합니다.',
          comment: reasonNote,
          bannerClass: 'bg-danger-container border-danger/30 text-on-danger-container',
          iconWrapClass: 'bg-danger text-on-danger',
          badgeClass: 'bg-danger text-on-danger',
          kpiBadgeClass: 'bg-danger-container text-on-danger-container',
          icon: 'error'
        };
      }

      function renderBannerAndKpis(stats) {
        const info = getGradeInfo(stats);

        const banner = document.getElementById('status-banner');
        banner.className = 'rounded-md border p-gutter-lg flex flex-col sm:flex-row sm:items-start gap-gutter-md transition-colors duration-surface-enter ease-surface-enter ' + info.bannerClass;

        const iconWrap = document.getElementById('banner-icon-wrap');
        iconWrap.className = 'w-11 h-11 rounded-full flex items-center justify-center shrink-0 ' + info.iconWrapClass;
        document.getElementById('banner-icon').textContent = info.icon;

        const gradeBadge = document.getElementById('banner-grade-badge');
        gradeBadge.className = 'inline-flex items-center px-2.5 py-0.5 rounded-full font-label text-label-sm ' + info.badgeClass;
        gradeBadge.textContent = info.grade;

        document.getElementById('banner-headline').textContent = info.headline;
        document.getElementById('banner-comment').textContent = info.comment;
        const procName = elProcessName.value.trim() || '지정되지 않은 공정';
        document.getElementById('banner-process-meta').textContent = `대상 공정: ${procName} · 샘플 ${stats.n}개 기준`;

        // KPI 1: Cpk (무한대/산포없음 안전 포맷 적용)
        document.getElementById('kpi-cpk-value').textContent = formatCapability(stats.cpk);
        const cpkBadge = document.getElementById('kpi-cpk-badge');
        cpkBadge.className = 'px-2 py-0.5 rounded-full font-label text-label-sm ' + info.kpiBadgeClass;
        cpkBadge.textContent = info.badgeText;

        // KPI 2: Cp (무한대/산포없음 안전 포맷 적용)
        document.getElementById('kpi-cp-value').textContent = formatCapability(stats.cp);

        // KPI 3: Mean & StdDev
        document.getElementById('kpi-mean-value').textContent = stats.mean.toFixed(3);
        document.getElementById('kpi-std-value').textContent = stats.std.toFixed(4);
        document.getElementById('kpi-bias-badge').textContent = `k=${stats.k.toFixed(2)}`;
<!-- ... existing code ... -->
      function renderHistogram(stats) {
        const container = document.getElementById('chart-container');
        const values = stats.rows.map(r => r.value);
        const minData = Math.min(...values, stats.lsl);
        const maxData = Math.max(...values, stats.usl);
        const span = maxData - minData || 0.1;
        const pad = span * 0.14;
        const xMin = minData - pad;
        const xMax = maxData + pad;

        // 4. 히스토그램 구간(Bin)이 LSL과 USL 규격선과 정확히 맞물리도록 분할하여 정상/불량 막대 혼재 방지
        const specSpan = stats.usl - stats.lsl;
        const innerBins = Math.min(8, Math.max(4, Math.round(Math.sqrt(values.length))));
        const binWidth = specSpan / innerBins;

        const leftExtraBins = Math.max(1, Math.ceil((stats.lsl - xMin) / binWidth));
        const rightExtraBins = Math.max(1, Math.ceil((xMax - stats.usl) / binWidth));

        const alignedXMin = stats.lsl - leftExtraBins * binWidth;
        const totalBins = leftExtraBins + innerBins + rightExtraBins;
        const alignedXMax = alignedXMin + totalBins * binWidth;

        const bins = Array.from({ length: totalBins }, (_, i) => {
          const start = alignedXMin + i * binWidth;
          const end = alignedXMin + (i + 1) * binWidth;
          const isOut = i < leftExtraBins || i >= leftExtraBins + innerBins;
          return {
            start,
            end,
            count: 0,
            isOut
          };
        });

        const EPS = 1e-12;
        values.forEach(v => {
          let idx;
          if (v < stats.lsl - EPS) {
            idx = Math.floor((v - alignedXMin) / binWidth);
            idx = Math.max(0, Math.min(leftExtraBins - 1, idx));
          } else if (v > stats.usl + EPS) {
            idx = leftExtraBins + innerBins + Math.floor((v - stats.usl) / binWidth);
            idx = Math.max(leftExtraBins + innerBins, Math.min(totalBins - 1, idx));
          } else {
            idx = leftExtraBins + Math.floor((v - stats.lsl) / binWidth);
            idx = Math.max(leftExtraBins, Math.min(leftExtraBins + innerBins - 1, idx));
          }
          bins[idx].count++;
        });

        const maxCount = Math.max(1, ...bins.map(b => b.count));

        const W = 720;
        const H = 260;
        const margin = { top: 34, right: 24, bottom: 38, left: 40 };
        const plotW = W - margin.left - margin.right;
        const plotH = H - margin.top - margin.bottom;

        const xScale = val => margin.left + ((val - alignedXMin) / (alignedXMax - alignedXMin)) * plotW;
        const yScale = cnt => margin.top + plotH - (cnt / maxCount) * plotH;

        let svg = `<svg viewBox="0 0 ${W} ${H}" class="w-full h-auto select-none" role="img" aria-label="공정 분포 히스토그램 및 규격선 차트">`;

        // Horizontal gridlines
        const yTicks = Math.min(5, maxCount);
        for (let i = 0; i <= yTicks; i++) {
          const val = Math.round((maxCount / yTicks) * i);
          const y = yScale(val);
          svg += `<line x1="${margin.left}" y1="${y}" x2="${W - margin.right}" y2="${y}" stroke="#E2E8F0" stroke-width="1" />`;
          svg += `<text x="${margin.left - 8}" y="${y + 4}" text-anchor="end" font-size="11" fill="#64748B" font-family="Source Code Pro, monospace">${val}</text>`;
        }

        // Spec zone subtle tint
        const xLsl = xScale(stats.lsl);
        const xUsl = xScale(stats.usl);
        svg += `<rect x="${xLsl}" y="${margin.top}" width="${Math.max(0, xUsl - xLsl)}" height="${plotH}" fill="#EFF6FF" opacity="0.55" />`;

        // Histogram bars
        bins.forEach(b => {
          const bx = xScale(b.start) + 2;
          const bw = Math.max(4, xScale(b.end) - xScale(b.start) - 4);
          const by = yScale(b.count);
          const bh = Math.max(0, margin.top + plotH - by);
          const fill = b.isOut ? '#DC2626' : '#3B82F6';
          const opacity = b.count === 0 ? '0' : b.isOut ? '0.88' : '0.82';
          svg += `<rect x="${bx}" y="${by}" width="${bw}" height="${bh}" rx="3" fill="${fill}" opacity="${opacity}"><title>${b.start.toFixed(3)} ~ ${b.end.toFixed(3)}: ${b.count}개</title></rect>`;
          if (b.count > 0) {
            svg += `<text x="${bx + bw / 2}" y="${by - 5}" text-anchor="middle" font-size="11" font-weight="600" fill="${b.isOut ? '#B91C1C' : '#1E293B'}" font-family="Source Code Pro, monospace">${b.count}</text>`;
          }
        });

        // Target line (gray dashed)
        const xTarget = xScale(stats.target);
        svg += `<line x1="${xTarget}" y1="${margin.top}" x2="${xTarget}" y2="${margin.top + plotH}" stroke="#64748B" stroke-width="1.5" stroke-dasharray="4 4" />`;
        svg += `<text x="${xTarget}" y="${margin.top - 16}" text-anchor="middle" font-size="11" font-weight="600" fill="#475569" font-family="Instrument Sans, sans-serif">목표 ${stats.target.toFixed(2)}</text>`;

        // Mean line (blue solid)
        const xMean = xScale(stats.mean);
        svg += `<line x1="${xMean}" y1="${margin.top}" x2="${xMean}" y2="${margin.top + plotH}" stroke="#004AC6" stroke-width="2.5" />`;
        svg += `<text x="${xMean}" y="${margin.top - 4}" text-anchor="middle" font-size="11" font-weight="700" fill="#004AC6" font-family="Instrument Sans, sans-serif">평균 ${stats.mean.toFixed(3)}</text>`;

        // LSL & USL lines (red dashed)
        svg += `<line x1="${xLsl}" y1="${margin.top}" x2="${xLsl}" y2="${margin.top + plotH}" stroke="#B91C1C" stroke-width="2" stroke-dasharray="5 4" />`;
        svg += `<text x="${xLsl}" y="${margin.top - 16}" text-anchor="middle" font-size="11" font-weight="700" fill="#B91C1C" font-family="Source Code Pro, monospace">LSL ${stats.lsl.toFixed(2)}</text>`;

        svg += `<line x1="${xUsl}" y1="${margin.top}" x2="${xUsl}" y2="${margin.top + plotH}" stroke="#B91C1C" stroke-width="2" stroke-dasharray="5 4" />`;
        svg += `<text x="${xUsl}" y="${margin.top - 16}" text-anchor="middle" font-size="11" font-weight="700" fill="#B91C1C" font-family="Source Code Pro, monospace">USL ${stats.usl.toFixed(2)}</text>`;

        // X-axis baseline & labels
        svg += `<line x1="${margin.left}" y1="${margin.top + plotH}" x2="${W - margin.right}" y2="${margin.top + plotH}" stroke="#CBD5E1" stroke-width="1.5" />`;
        const xTicks = 5;
        for (let i = 0; i <= xTicks; i++) {
          const val = alignedXMin + ((alignedXMax - alignedXMin) / xTicks) * i;
          const x = xScale(val);
          svg += `<text x="${x}" y="${margin.top + plotH + 18}" text-anchor="middle" font-size="11" fill="#64748B" font-family="Source Code Pro, monospace">${val.toFixed(3)}</text>`;
        }

        svg += `</svg>`;
        container.innerHTML = svg;
      }
<!-- ... existing code ... -->
