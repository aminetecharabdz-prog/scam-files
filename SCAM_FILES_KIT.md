# SCAM FILES — CODE KIT (v2, approved style of episode #002)

Restore each block to the path in its heading before building. Project root: ~/video-env (Remotion 4.0.250). Paths `/home/claude/...` below = replace with `$HOME/...`. Fonts: copy @fontsource lilita-one / bebas-neue / luckiest-guy woff2 into public/fonts/. Soundfont: https://raw.githubusercontent.com/mrbumpy409/GeneralUser-GS/main/GeneralUser-GS.sf2 ; pip: tinysoundfont (--no-deps), scipy, soundfile, faster-whisper.

## FILE: src/chars.tsx
```tsx
import React from 'react';
import {staticFile, continueRender, delayRender} from 'remotion';

/* ---------- fonts ---------- */
const fh = delayRender('fonts');
Promise.all(
  [['Lilita', 'lilita-one'], ['Bebas', 'bebas-neue'], ['Luckiest', 'luckiest-guy']].map(([n, f]) =>
    new FontFace(n, `url(${staticFile(`fonts/${f}-latin-400-normal.woff2`)})`).load().then((x) => (document.fonts as any).add(x)),
  ),
).then(() => continueRender(fh)).catch(() => continueRender(fh));

export const OUT = '#0B1022';
export const BRAND = {red: '#FF3B30', yel: '#FFD60A', blu: '#3B82F6', grn: '#22C55E', txt: '#F5F7FF', sec: '#8C98C0', navy: '#0A0F1E'};

/* one global defs block */
export const Defs: React.FC = () => (
  <svg width={0} height={0} style={{position: 'absolute'}}>
    <defs>
      <filter id="glow" x="-50%" y="-50%" width="200%" height="200%"><feGaussianBlur stdDeviation="7" result="b" /><feMerge><feMergeNode in="b" /><feMergeNode in="b" /><feMergeNode in="SourceGraphic" /></feMerge></filter>
      <filter id="soft" x="-50%" y="-50%" width="200%" height="200%"><feGaussianBlur stdDeviation="14" /></filter>
      <radialGradient id="skinG" cx="38%" cy="35%" r="75%"><stop offset="0" stopColor="#FFDDBF" /><stop offset="0.7" stopColor="#F4C29C" /><stop offset="1" stopColor="#DFA37F" /></radialGradient>
      <linearGradient id="hoodieB" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stopColor="#5B9BFF" /><stop offset="0.55" stopColor="#3B82F6" /><stop offset="1" stopColor="#2559C4" /></linearGradient>
      <linearGradient id="hoodieR" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stopColor="#FF5A4E" /><stop offset="0.55" stopColor="#E3342A" /><stop offset="1" stopColor="#9E1C16" /></linearGradient>
      <linearGradient id="capG" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stopColor="#FFE55C" /><stop offset="1" stopColor="#F2B705" /></linearGradient>
      <radialGradient id="voidG" cx="50%" cy="45%" r="60%"><stop offset="0" stopColor="#141726" /><stop offset="1" stopColor="#030407" /></radialGradient>
    </defs>
  </svg>
);

type Arm = [number, number]; // [upper angle from down, elbow bend]
const limb = (sx: number, sy: number, side: number, a: Arm, l1: number, l2: number) => {
  const a1 = (a[0] * Math.PI) / 180, a2 = ((a[0] + a[1]) * Math.PI) / 180;
  const e = [sx + side * Math.sin(a1) * l1, sy + Math.cos(a1) * l1];
  const h = [e[0] + side * Math.sin(a2) * l2, e[1] + Math.cos(a2) * l2];
  return {e, h};
};
const tube = (pts: number[][], w: number, col: string, k?: string | number) => (
  <g key={k}>
    <path d={`M${pts.map((p) => p.join(',')).join(' L')}`} fill="none" stroke={OUT} strokeWidth={w + 12} strokeLinecap="round" strokeLinejoin="round" />
    <path d={`M${pts.map((p) => p.join(',')).join(' L')}`} fill="none" stroke={col} strokeWidth={w} strokeLinecap="round" strokeLinejoin="round" />
  </g>
);
const legsFor = (hipY: number, hipX: number, walk: number | undefined, sit: boolean, l1 = 82, l2 = 80) => {
  if (sit) return [[[-hipX, hipY], [-hipX + 70, hipY - 40], [-hipX + 80, hipY + 60]], [[hipX, hipY], [hipX + 70, hipY - 40], [hipX + 80, hipY + 60]]];
  if (walk === undefined) return [[[-hipX, hipY], [-hipX - 6, hipY + l1], [-hipX - 10, 0]], [[hipX, hipY], [hipX + 6, hipY + l1], [hipX + 10, 0]]];
  return [0, Math.PI].map((o, i) => {
    const th = Math.sin(walk + o) * 0.5;
    const bend = Math.max(0, Math.sin(walk + o + 1.4)) * 0.8;
    const x0 = (i ? 1 : -1) * hipX * 0.5;
    const k = [x0 + Math.sin(th) * l1, hipY + Math.cos(th) * l1];
    const f = [k[0] + Math.sin(th - bend) * l2, k[1] + Math.cos(th - bend) * l2];
    return [[x0, hipY], k, f];
  });
};
const Shoe: React.FC<{x: number; y: number; dir: number; col: string; sole: string}> = ({x, y, dir, col, sole}) => (
  <g transform={`translate(${x},${y}) scale(${dir},1)`}>
    <path d="M-30,-4 C-34,-34 6,-36 22,-22 C42,-18 50,-8 48,4 L-30,4 Z" fill={col} stroke={OUT} strokeWidth={7} strokeLinejoin="round" />
    <rect x={-32} y={0} width={82} height={12} rx={6} fill={sole} stroke={OUT} strokeWidth={6} />
  </g>
);
const Hand: React.FC<{x: number; y: number; col: string; r?: number}> = ({x, y, col, r = 25}) => (
  <g>
    <circle cx={x} cy={y} r={r} fill={col} stroke={OUT} strokeWidth={7} />
    <ellipse cx={x - r * 0.55} cy={y - r * 0.55} rx={r * 0.36} ry={r * 0.3} fill={col} stroke={OUT} strokeWidth={6} />
  </g>
);
export const PhoneProp: React.FC<{x: number; y: number; r?: number; glow?: string; s?: number}> = ({x, y, r = -10, glow = '#7CC4FF', s = 1}) => (
  <g transform={`translate(${x},${y}) rotate(${r}) scale(${s})`}>
    <rect x={-26} y={-48} width={52} height={92} rx={11} fill="#111628" stroke={OUT} strokeWidth={7} />
    <rect x={-19} y={-40} width={38} height={74} rx={6} fill={glow} />
    <rect x={-19} y={-40} width={38} height={30} rx={6} fill="#fff" opacity={0.25} />
  </g>
);

/* ================= JOE ================= */
export type JoeProps = {g: number; x: number; y: number; s?: number; expr?: string; look?: number; lookY?: number; tilt?: number; lean?: number; aL?: Arm; aR?: Arm; walk?: number; sit?: boolean; phone?: 'R' | 'L' | 'ear'; flip?: boolean; seed?: number; talk?: boolean; squash?: number; outfit?: 'cap' | 'det'};
export const Joe: React.FC<JoeProps> = (p) => {
  const {g} = p; const s = p.s ?? 1; const ex = p.expr ?? 'n';
  const br = Math.sin(g / 15 + (p.seed ?? 0)) * 3;
  const lean = p.lean ?? 0;
  const walkBob = p.walk !== undefined ? -Math.abs(Math.sin(p.walk)) * 9 : 0;
  const hipY = p.sit ? -60 : -150;
  const shY = (p.sit ? -240 : -330) + br;
  const sx = lean * 0.5;
  const L = limb(sx - 78, shY + 18, -1, p.aL ?? [14, 12], 92, 86);
  const R = limb(sx + 78, shY + 18, 1, p.aR ?? [14, 12], 92, 86);
  const legs = legsFor(hipY, 40, p.walk, !!p.sit);
  const hc = [sx + lean * 0.4, shY - 140];
  const per = 70 + ((p.seed ?? 1) * 29) % 60; const ph = (g + (p.seed ?? 1) * 13) % per;
  const blink = ph < 2 ? 0.5 : ph < 4 ? 0.08 : ph < 5 ? 0.5 : 1;
  const lk = (p.look ?? 0) * 9, lky = (p.lookY ?? 0) * 8;
  const big = ex === 'shock' ? 1.15 : 1;
  const pr = ex === 'shock' ? 10 : 15;
  const talkO = p.talk ? 0.4 + 0.6 * Math.abs(Math.sin(g * 0.9)) : 0;
  const sq = p.squash ?? 0;
  const det = p.outfit === 'det';
  const brow = {n: [0, 0], shock: [-16, 0], happy: [-8, 0], worry: [-6, 14], sad: [-2, 16], angry: [6, -16], think: [-10, 6]}[ex as 'n'] ?? [0, 0];
  return (
    <g transform={`translate(${p.x},${p.y + walkBob})`}>
      <ellipse cx={0} cy={4 - walkBob} rx={95 * s} ry={14 * s} fill="#000" opacity={0.35} />
      <g transform={`scale(${s * (p.flip ? -1 : 1) * (1 + sq * 0.08)},${s * (1 - sq * 0.08)})`}>
        {/* legs */}
        {legs.map((l, i) => tube(l, 46, det ? '#3A2A22' : '#25365F', 'l' + i))}
        {legs.map((l, i) => <Shoe key={'s' + i} x={l[2][0]} y={l[2][1] - 8} dir={i ? 1 : -1} col={det ? '#5A3A22' : '#F5F7FF'} sole={det ? '#2A1A10' : BRAND.yel} />)}
        {/* back arm */}
        {tube([[sx - 70, shY + 18], L.e, L.h], 42, det ? '#A9824C' : '#2F6FE0', 'al')}
        <Hand x={L.h[0]} y={L.h[1]} col="url(#skinG)" />
        {p.phone === 'L' && <PhoneProp x={L.h[0] + 4} y={L.h[1] - 34} r={10} />}
        {det && (<g transform={`translate(${sx},0)`}>
          <path d={`M-80,${shY - 12} Q-110,${shY - 4} -106,${shY + 40} L-118,${hipY + 70} Q-118,${hipY + 90} -90,${hipY + 90} L90,${hipY + 90} Q118,${hipY + 90} 118,${hipY + 70} L106,${shY + 40} Q110,${shY - 4} 80,${shY - 12} Z`} fill="#C89A5C" stroke={OUT} strokeWidth={8} strokeLinejoin="round" />
          <path d={`M-40,${shY - 10} L0,${shY + 70} L40,${shY - 10}`} fill="#F5F7FF" stroke={OUT} strokeWidth={6} strokeLinejoin="round" />
          <path d={`M-8,${shY + 30} L0,${shY + 70} L8,${shY + 30} L0,${shY + 18}Z`} fill={BRAND.red} stroke={OUT} strokeWidth={4} />
          <path d={`M-70,${shY - 6} L-20,${shY + 90} L-60,${shY + 80}Z M70,${shY - 6} L20,${shY + 90} L60,${shY + 80}Z`} fill="#A9824C" stroke={OUT} strokeWidth={6} strokeLinejoin="round" />
          <rect x={-112} y={hipY - 34} width={224} height={26} rx={8} fill="#5A3A22" stroke={OUT} strokeWidth={6} />
          <rect x={-16} y={hipY - 38} width={32} height={34} rx={6} fill={BRAND.yel} stroke={OUT} strokeWidth={5} />
        </g>)}
        {!det && (<>
        {/* torso */}
        <g transform={`translate(${sx},0)`}>
          <path d={`M-74,${shY - 12} Q-104,${shY - 6} -100,${shY + 40} L-94,${hipY + 4} Q-94,${hipY + 30} -62,${hipY + 30} L62,${hipY + 30} Q94,${hipY + 30} 94,${hipY + 4} L100,${shY + 40} Q104,${shY - 6} 74,${shY - 12} Z`} fill="url(#hoodieB)" stroke={OUT} strokeWidth={8} strokeLinejoin="round" />
          <path d={`M-54,${hipY - 40} L54,${hipY - 40} L44,${hipY + 4} L-44,${hipY + 4} Z`} fill="#2D6BDA" stroke={OUT} strokeWidth={5} strokeLinejoin="round" opacity={0.9} />
          <ellipse cx={0} cy={shY - 8} rx={70} ry={24} fill="#2559C4" stroke={OUT} strokeWidth={7} />
          <path d={`M-16,${shY + 8} L-20,${shY + 62}M16,${shY + 8} L20,${shY + 62}`} stroke="#F5F7FF" strokeWidth={6} strokeLinecap="round" />
          <circle cx={-20} cy={shY + 66} r={6} fill="#F5F7FF" /><circle cx={20} cy={shY + 66} r={6} fill="#F5F7FF" />
          <path d={`M-92,${shY + 60} Q-86,${hipY - 20} -80,${hipY + 10}`} stroke="#8FBAFF" strokeWidth={5} fill="none" opacity={0.6} strokeLinecap="round" />
        </g>
        </>)}
        {/* head */}
        <g transform={`translate(${hc[0]},${hc[1]}) rotate(${p.tilt ?? 0}) translate(0,${-0})`}>
          <circle cx={-114} cy={8} r={24} fill="url(#skinG)" stroke={OUT} strokeWidth={7} />
          <circle cx={114} cy={8} r={24} fill="url(#skinG)" stroke={OUT} strokeWidth={7} />
          <ellipse cx={0} cy={0} rx={118} ry={112} fill="url(#skinG)" stroke={OUT} strokeWidth={8} />
          <path d="M-104,-40 Q-120,10 -96,40" stroke="#6B3E22" strokeWidth={20} strokeLinecap="round" fill="none" />
          <path d="M104,-40 Q120,10 96,40" stroke="#6B3E22" strokeWidth={20} strokeLinecap="round" fill="none" />
          <ellipse cx={-62} cy={44} rx={22} ry={12} fill="#F2877A" opacity={0.55} />
          <ellipse cx={62} cy={44} rx={22} ry={12} fill="#F2877A" opacity={0.55} />
          {/* eyes */}
          {ex === 'happy' ? (
            <g fill="none" stroke={OUT} strokeWidth={9} strokeLinecap="round"><path d="M-66,6 Q-42,-22 -18,6" /><path d="M18,6 Q42,-22 66,6" /></g>
          ) : (
            [-42, 42].map((ex2, i) => (
              <g key={i} transform={`translate(${ex2},${2}) scale(${big},${big * blink})`}>
                <ellipse cx={0} cy={0} rx={29} ry={35} fill="#fff" stroke={OUT} strokeWidth={7} />
                <circle cx={lk} cy={lky + 4} r={pr} fill={OUT} />
                <circle cx={lk - 5} cy={lky - 3} r={5} fill="#fff" />
                {ex === 'sad' && <path d="M-34,-36 L34,-36 L34,-6 Q0,-16 -34,-6Z" fill="#E9AE88" stroke={OUT} strokeWidth={6} />}
              </g>
            ))
          )}
          <path d="M4,26 Q14,40 0,46" stroke="#C98663" strokeWidth={7} fill="none" strokeLinecap="round" />
          {/* mouth */}
          {(() => {
            if (talkO > 0 && ex !== 'shock') return <ellipse cx={0} cy={72} rx={22} ry={6 + 16 * talkO} fill="#6A1424" stroke={OUT} strokeWidth={6} />;
            if (ex === 'shock') return <g><ellipse cx={0} cy={74} rx={26} ry={30} fill="#6A1424" stroke={OUT} strokeWidth={7} /><ellipse cx={0} cy={90} rx={14} ry={8} fill="#F0727E" /></g>;
            if (ex === 'happy') return <g><path d="M-40,58 Q0,108 40,58 Z" fill="#6A1424" stroke={OUT} strokeWidth={7} strokeLinejoin="round" /><path d="M-32,62 L32,62 L28,72 L-28,72Z" fill="#fff" /></g>;
            if (ex === 'sad') return <path d="M-26,84 Q0,62 26,84" stroke={OUT} strokeWidth={8} fill="none" strokeLinecap="round" />;
            if (ex === 'worry') return <path d="M-26,78 q9,-9 18,0 q9,9 18,0 q5,-5 8,-3" stroke={OUT} strokeWidth={7} fill="none" strokeLinecap="round" />;
            if (ex === 'angry') return <path d="M-24,78 L24,74" stroke={OUT} strokeWidth={8} strokeLinecap="round" />;
            if (ex === 'think') return <path d="M-10,78 Q12,72 28,66" stroke={OUT} strokeWidth={8} fill="none" strokeLinecap="round" />;
            return <path d="M-24,70 Q0,88 24,70" stroke={OUT} strokeWidth={8} fill="none" strokeLinecap="round" />;
          })()}
          {ex === 'worry' && <path d="M96,-30 Q108,-6 96,4 Q84,-6 96,-30Z" fill="#9FD8FF" stroke={OUT} strokeWidth={4} />}
          {det && (<g>
            <path d="M-170,-34 Q0,-6 170,-34 Q184,-14 150,-6 Q0,20 -150,-6 Q-184,-14 -170,-34Z" fill="#1B2240" stroke={OUT} strokeWidth={8} strokeLinejoin="round" />
            <path d="M-104,-30 C-110,-120 -60,-160 0,-140 C60,-160 110,-120 104,-30 Z" fill="#26305A" stroke={OUT} strokeWidth={8} strokeLinejoin="round" />
            <path d="M-30,-140 Q0,-118 30,-140" stroke={OUT} strokeWidth={6} fill="none" />
            <rect x={-104} y={-62} width={208} height={30} fill={BRAND.yel} stroke={OUT} strokeWidth={6} />
          </g>)}
          {!det && (<>
          {/* cap */}
          <path d="M-121,-40 C-128,-150 128,-150 121,-40 Z" fill="url(#capG)" stroke={OUT} strokeWidth={8} strokeLinejoin="round" />
          <path d="M0,-130 L0,-44" stroke="#D99A00" strokeWidth={5} />
          <circle cx={0} cy={-132} r={9} fill="#F2B705" stroke={OUT} strokeWidth={5} />
          <path d="M-128,-42 Q10,-14 168,-58 Q176,-40 150,-28 Q10,6 -124,-22 Z" fill="#F2B705" stroke={OUT} strokeWidth={8} strokeLinejoin="round" />
          <g transform="translate(-48,-86)"><rect x={-26} y={-22} width={52} height={44} rx={12} fill={BRAND.red} stroke={OUT} strokeWidth={6} /><text y={14} textAnchor="middle" fontFamily="Lilita" fontSize={36} fill="#fff">!</text></g>
          {/* brows */}
          </>)}
          <g stroke="#4A2A16" strokeWidth={12} strokeLinecap="round">
            <path d={`M-66,${-30 + brow[0] + brow[1] * 0.2} L-22,${-32 + brow[0] - brow[1]}`} />
            <path d={`M22,${-32 + brow[0] - brow[1]} L66,${-30 + brow[0] + brow[1] * 0.2}`} />
          </g>
        </g>
        {/* front arm */}
        {tube([[sx + 70, shY + 18], R.e, R.h], 42, det ? '#C89A5C' : '#3B82F6', 'ar')}
        {p.phone === 'R' && <PhoneProp x={R.h[0] - 6} y={R.h[1] - 36} r={-10} />}
        {p.phone === 'ear' && <PhoneProp x={R.h[0] - 4} y={R.h[1] - 30} r={20} />}
        <Hand x={R.h[0]} y={R.h[1]} col="url(#skinG)" />
      </g>
    </g>
  );
};

/* ================= THE HOOD ================= */
export type HoodProps = {g: number; x: number; y: number; s?: number; expr?: string; tilt?: number; aL?: Arm; aR?: Arm; walk?: number; flip?: boolean; reveal?: number; headset?: boolean; phone?: 'R'; talk?: boolean; card?: boolean; lean?: number};
export const Hood: React.FC<HoodProps> = (p) => {
  const {g} = p; const s = p.s ?? 1; const ex = p.expr ?? 'evil';
  const br = Math.sin(g / 17) * 3;
  const lean = p.lean ?? 0;
  const walkBob = p.walk !== undefined ? -Math.abs(Math.sin(p.walk)) * 8 : 0;
  const hipY = -165, shY = -360 + br, sx = lean * 0.5;
  const L = limb(sx - 72, shY + 20, -1, p.aL ?? [12, 14], 100, 92);
  const R = limb(sx + 72, shY + 20, 1, p.aR ?? [12, 14], 100, 92);
  const legs = legsFor(hipY, 34, p.walk, false, 90, 86);
  const hc = [sx + lean * 0.5, shY - 135];
  const rv = p.reveal ?? 1;
  const talkO = p.talk ? 0.3 + 0.7 * Math.abs(Math.sin(g * 0.85)) : 0;
  const flick = 0.85 + 0.15 * Math.sin(g * 0.7);
  return (
    <g transform={`translate(${p.x},${p.y + walkBob})`}>
      <ellipse cx={0} cy={4 - walkBob} rx={90 * s} ry={14 * s} fill="#000" opacity={0.4} />
      <g transform={`scale(${s * (p.flip ? -1 : 1)},${s})`}>
        {legs.map((l, i) => tube(l, 40, '#171B2C', 'l' + i))}
        {legs.map((l, i) => <Shoe key={'s' + i} x={l[2][0]} y={l[2][1] - 8} dir={i ? 1 : -1} col="#2A2F45" sole={BRAND.red} />)}
        {tube([[sx - 64, shY + 20], L.e, L.h], 38, '#B8241C', 'al')}
        <Hand x={L.h[0]} y={L.h[1]} col="#23273A" r={23} />
        <g transform={`translate(${sx},0)`}>
          <path d={`M-70,${shY - 10} Q-100,${shY} -96,${shY + 50} L-88,${hipY + 20} Q-86,${hipY + 44} -56,${hipY + 44} L56,${hipY + 44} Q86,${hipY + 44} 88,${hipY + 20} L96,${shY + 50} Q100,${shY} 70,${shY - 10} Z`} fill="url(#hoodieR)" stroke={OUT} strokeWidth={8} strokeLinejoin="round" />
          <path d={`M-50,${hipY - 30} L50,${hipY - 30} L42,${hipY + 16} L-42,${hipY + 16} Z`} fill="#A51F1A" stroke={OUT} strokeWidth={5} strokeLinejoin="round" />
          <path d={`M0,${shY + 10} L0,${hipY + 40}`} stroke="#8E1812" strokeWidth={5} />
        </g>
        <g transform={`translate(${hc[0]},${hc[1]}) rotate(${p.tilt ?? 0})`}>
          {/* hood shell */}
          <path d="M-128,70 C-150,-60 -90,-150 4,-156 C96,-150 150,-60 128,70 C100,104 -100,104 -128,70Z" fill="url(#hoodieR)" stroke={OUT} strokeWidth={8} strokeLinejoin="round" />
          {/* void face */}
          <ellipse cx={6} cy={8} rx={88} ry={92} fill="url(#voidG)" stroke="#6E120D" strokeWidth={8} />
          {/* eyes */}
          <g filter="url(#glow)" opacity={flick}>
            {ex === 'smile' ? (
              <g fill="none" stroke="#FFE14D" strokeWidth={10} strokeLinecap="round"><path d="M-46,-2 Q-28,-22 -10,-2" /><path d="M22,-2 Q40,-22 58,-2" /></g>
            ) : (
              <g fill="#FFE14D">
                <path d={`M-52,${-14 + (1 - rv) * 10} L-10,${2} L-14,${14 - (1 - rv) * 6} Q-40,${16 - (1 - rv) * 6} -52,${-14 + (1 - rv) * 10}Z`} />
                <path d={`M64,${-14 + (1 - rv) * 10} L22,${2} L26,${14 - (1 - rv) * 6} Q52,${16 - (1 - rv) * 6} 64,${-14 + (1 - rv) * 10}Z`} />
              </g>
            )}
          </g>
          {/* grin */}
          {rv > 0.05 && (
            <g opacity={rv}>
              {talkO > 0 ? (
                <ellipse cx={6} cy={50} rx={34} ry={6 + 16 * talkO} fill="#1A0608" stroke="#F5F7FF" strokeWidth={5} />
              ) : (
                <g>
                  <path d="M-44,36 Q6,86 58,34 Q8,62 -44,36Z" fill="#F5F7FF" />
                  <path d="M-30,44 L-26,56 M-14,50 L-12,62 M2,52 L2,64 M18,51 L16,63 M34,46 L30,58" stroke="#1A0608" strokeWidth={4} />
                </g>
              )}
            </g>
          )}
          {p.headset && (
            <g>
              <path d="M-112,-20 C-110,-150 120,-150 118,-20" stroke="#1E2233" strokeWidth={14} fill="none" />
              <rect x={-132} y={-30} width={34} height={64} rx={14} fill="#2A2F45" stroke={OUT} strokeWidth={6} />
              <path d="M-112,30 Q-90,80 -20,70" stroke="#2A2F45" strokeWidth={8} fill="none" strokeLinecap="round" />
              <circle cx={-18} cy={70} r={10} fill={BRAND.red} filter="url(#glow)" />
            </g>
          )}
        </g>
        {tube([[sx + 64, shY + 20], R.e, R.h], 38, '#E3342A', 'ar')}
        {p.phone === 'R' && <PhoneProp x={R.h[0] - 6} y={R.h[1] - 36} r={-10} glow="#FF9A92" />}
        {p.card && (
          <g transform={`translate(${R.h[0]},${R.h[1] - 40}) rotate(-16)`}>
            <rect x={-56} y={-36} width={112} height={72} rx={10} fill="#2D3658" stroke={OUT} strokeWidth={6} />
            <rect x={-42} y={-16} width={26} height={20} rx={4} fill={BRAND.yel} />
          </g>
        )}
        <Hand x={R.h[0]} y={R.h[1]} col="#23273A" r={23} />
      </g>
    </g>
  );
};
```

## FILE: src/EpTemplate.tsx
```tsx
import React from 'react';
import {AbsoluteFill, useCurrentFrame, interpolate, Easing, spring, random} from 'remotion';
import words from './words2.json';
import {Defs, Joe, Hood, OUT, BRAND as C, PhoneProp} from './chars';

export const DUR2 = 1184;
const FPS = 30;
const S = (t: number) => Math.round(t * FPS);
const CL = {extrapolateLeft: 'clamp' as const, extrapolateRight: 'clamp' as const};
const EO = Easing.bezier(0.22, 1, 0.36, 1);
const lerp = (g: number, a: number, b: number, v0: number, v1: number, e: any = EO) => interpolate(g, [a, b], [v0, v1], {...CL, easing: e});
const kf = (g: number, k: number[][], e: any = EO) => {
  if (g <= k[0][0]) return k[0][1];
  for (let i = 0; i < k.length - 1; i++) if (g <= k[i + 1][0]) return interpolate(g, [k[i][0], k[i + 1][0]], [k[i][1], k[i + 1][1]], {...CL, easing: e});
  return k[k.length - 1][1];
};
const sp = (g: number, a: number, c = {damping: 12, stiffness: 170, mass: 0.7}) => (g < a ? 0 : spring({frame: g - a, fps: FPS, config: c}));
const punch = (g: number, h: number, amt = 0.15) => (g >= h ? 1 + amt * Math.exp(-(g - h) / 4) * Math.cos((g - h) / 2) : 1);
const shake = (g: number, hits: number[], amp = 16) => {
  let x = 0, y = 0;
  for (const h of hits) if (g >= h && g < h + 22) { const k = Math.exp(-(g - h) / 4) * amp; x += Math.sin((g - h) * 2.7) * k; y += Math.cos((g - h) * 3.3) * k * 0.7; }
  return {x, y};
};
const F = {t: "'Lilita', sans-serif", n: "'Bebas', 'Anton', sans-serif", b: "'Montserrat', 'DM Sans', sans-serif"};

const T = {
  whatever: S(2.64), dont: S(3.76), google: S(4.04), number1: S(5.62), line: S(6.76), endless: S(7.66), search: S(8.3), tap: S(9.56),
  thank: S(11.28), rebook: S(12.58), calm: S(14.24), fast: S(14.82), sounds: S(15.72), airline1: S(17.5), fee: S(18.34), feeW: S(19.3),
  card: S(20.12), worst: S(21.48), thatnum: S(23.14), never: S(24.2), scammers: S(26.14), topres: S(26.94), wait: S(27.68), flights: S(28.34),
  real: S(29.6), rebooks: S(30.48), free: S(31.72), only: S(32.98), inside: S(34.04), app: S(35.48), because: S(36.14), flights2: S(37.78),
};

/* ============ shared visuals ============ */
const Wrap: React.FC<{g: number; a: number; b: number; inT?: string; outT?: string; children: React.ReactNode}> = ({g, a, b, inT, outT, children}) => {
  const D = 9;
  const pi = lerp(g, a, a + D, 0, 1), po = lerp(g, b - D, b, 0, 1, Easing.in(Easing.cubic));
  let tf = '', op = 1, bl = 0; let clip: string | undefined;
  if (inT === 'zoom') { tf += `scale(${1.6 - 0.6 * pi}) `; op *= pi; bl += (1 - pi) * 18; }
  if (inT === 'whip') { tf += `translateX(${(1 - pi) * 1100}px) `; bl += (1 - pi) * 26; }
  if (inT === 'whipL') { tf += `translateX(${-(1 - pi) * 1100}px) `; bl += (1 - pi) * 26; }
  if (inT === 'up') { tf += `translateY(${(1 - pi) * 1920}px) `; bl += (1 - pi) * 22; }
  if (inT === 'iris') clip = `circle(${pi * 120}% at 50% 45%)`;
  if (inT === 'glitch') { const j = 1 - pi; tf += `translateX(${(random('gx' + g) - 0.5) * 120 * j}px) skewX(${j * 10}deg) `; op *= Math.min(1, pi * 2.5); }
  if (inT === 'fade') op *= pi;
  if (outT === 'zoom') { tf += `scale(${1 + po * 2.5}) `; op *= 1 - po; bl += po * 18; }
  if (outT === 'whip') { tf += `translateX(${-po * 1100}px) `; bl += po * 26; }
  if (outT === 'whipR') { tf += `translateX(${po * 1100}px) `; bl += po * 26; }
  if (outT === 'down') { tf += `translateY(${-po * 1920}px) `; bl += po * 22; }
  if (outT === 'fade') op *= 1 - po;
  return <AbsoluteFill style={{transform: tf || undefined, opacity: op, filter: bl > 0.5 ? `blur(${bl}px)` : undefined, clipPath: clip, transformOrigin: '50% 45%', overflow: 'hidden'}}>{children}</AbsoluteFill>;
};
const Cam: React.FC<{g: number; s?: number; hits?: number[]; amp?: number; ox?: string; x?: number; y?: number; children: React.ReactNode}> = ({g, s = 1, hits = [], amp = 16, ox = '50% 50%', x = 0, y = 0, children}) => {
  const sh = shake(g, hits, amp);
  return <AbsoluteFill style={{transform: `translate(${x + Math.sin(g / 41) * 6 + sh.x}px,${y + Math.cos(g / 53) * 5 + sh.y}px) scale(${1 + (s - 1) * 0.35 + 0.006 * Math.sin(g / 67)})`, transformOrigin: '50% 37%'}}>{children}</AbsoluteFill>;
};
const Bokeh: React.FC<{g: number; c1: string; c2: string; dots?: string[]}> = ({g, c1, c2, dots = ['#7C5CFF', '#FF5FA2', '#3B82F6', '#22D3EE']}) => (
  <AbsoluteFill style={{background: `radial-gradient(circle at 50% 35%, ${c1} 0%, ${c2} 75%)`}}>
    <svg width={1080} height={1920} style={{position: 'absolute'}}>
      {Array.from({length: 16}).map((_, i) => {
        const r = 40 + random('br' + i) * 110;
        const x = (random('bx' + i) * 1300 - 110 + g * (random('bv' + i) - 0.5) * 1.6) % 1300;
        const y = random('by' + i) * 1920 + Math.sin(g / 40 + i) * 30;
        return <circle key={i} cx={x} cy={y} r={r} fill={dots[i % dots.length]} opacity={0.14 + random('bo' + i) * 0.14} filter="url(#soft)" />;
      })}
    </svg>
  </AbsoluteFill>
);
const PhoneUI: React.FC<{x: number; y: number; w: number; h: number; s?: number; r?: number; o?: string; children: React.ReactNode; glow?: string}> = ({x, y, w, h, s = 1, r = 0, o = '50% 50%', children, glow = 'rgba(124,92,255,.45)'}) => (
  <div style={{position: 'absolute', left: x, top: y, width: w, height: h, transform: `rotate(${r}deg) scale(${s})`, transformOrigin: o, borderRadius: 64, background: '#0B0F1E', border: '4px solid #3A4472', boxShadow: `0 50px 110px rgba(0,0,0,.55), 0 0 90px ${glow}`}}>
    <div style={{position: 'absolute', inset: 14, borderRadius: 52, overflow: 'hidden', background: '#F5F7FF'}}>{children}</div>
    <div style={{position: 'absolute', top: 26, left: w / 2 - 60, width: 120, height: 32, borderRadius: 18, background: '#05070F'}} />
  </div>
);
const Stamp: React.FC<{g: number; at: number; text: string; col: string; x: number; y: number; r?: number; size?: number}> = ({g, at, text, col, x, y, r = -12, size = 110}) => {
  const p = sp(g, at, {damping: 14, stiffness: 240, mass: 0.6});
  if (p <= 0) return null;
  return <div style={{position: 'absolute', left: x, top: y, padding: '4px 30px', border: `12px solid ${col}`, borderRadius: 22, fontFamily: F.t, fontSize: size, color: col, transform: `rotate(${r}deg) scale(${2.4 - 1.4 * p})`, opacity: Math.min(1, p * 1.6), background: 'rgba(255,255,255,.88)', boxShadow: `0 0 40px ${col}88`, whiteSpace: 'nowrap', transformOrigin: 'center'}}>{text}</div>;
};

/* ============ airport terminal ============ */
export const Plane: React.FC<{x: number; y: number; s?: number; r?: number; gear?: boolean}> = ({x, y, s = 1, r = 0, gear}) => (
  <g transform={`translate(${x},${y}) rotate(${r}) scale(${s})`}>
    <defs>
      <linearGradient id="fus" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stopColor="#FFFFFF" /><stop offset="0.55" stopColor="#E9EDF7" /><stop offset="0.8" stopColor="#B9C2D8" /><stop offset="1" stopColor="#8E98B4" /></linearGradient>
      <linearGradient id="fin" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stopColor="#2F6BFF" /><stop offset="1" stopColor="#163C9E" /></linearGradient>
      <linearGradient id="eng" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stopColor="#F2F4FA" /><stop offset="1" stopColor="#9AA3BD" /></linearGradient>
    </defs>
    {/* far wing */}
    <path d="M40,-8 L-90,-8 L-230,-70 L-200,-74 Z" fill="#AEB7CE" />
    {/* tail fin */}
    <path d="M-300,-48 L-410,-230 L-352,-232 L-210,-48 Z" fill="url(#fin)" />
    <path d="M-392,-200 L-345,-200 L-300,-130 L-356,-130Z" fill={C.yel} opacity={0.95} />
    {/* fuselage */}
    <path d="M-430,-6 Q-420,-44 -360,-50 L330,-50 Q400,-50 440,-22 Q462,-4 452,14 Q436,46 340,52 L-330,52 Q-400,44 -430,-6Z" fill="url(#fus)" stroke="#5E6A8C" strokeWidth={2} />
    <path d="M-360,-8 L430,-8" stroke="#1F4FD8" strokeWidth={9} />
    <path d="M-360,4 L420,4" stroke={C.yel} strokeWidth={4} />
    {Array.from({length: 30}).map((_, i) => <rect key={i} x={-290 + i * 21} y={-30} width={10} height={14} rx={5} fill="#22314F" />)}
    <path d="M392,-34 L428,-30 Q440,-24 444,-16 L398,-18 Z" fill="#1A2440" />
    <rect x={300} y={-38} width={22} height={40} rx={6} fill="none" stroke="#8E98B4" strokeWidth={2} />
    <rect x={-300} y={-38} width={20} height={40} rx={6} fill="none" stroke="#8E98B4" strokeWidth={2} />
    {/* horizontal stabilizer */}
    <path d="M-330,-4 L-440,-30 L-410,-34 L-290,-14Z" fill="#C9D0E2" stroke="#5E6A8C" strokeWidth={2} />
    {/* near wing */}
    <path d="M90,20 L-60,20 L-250,110 L-200,116 Z" fill="#D7DDEB" stroke="#5E6A8C" strokeWidth={2} />
    {/* engine */}
    <rect x={-20} y={44} width={140} height={54} rx={27} fill="url(#eng)" stroke="#5E6A8C" strokeWidth={2} />
    <ellipse cx={118} cy={71} rx={10} ry={25} fill="#1A2440" />
    <rect x={-34} y={56} width={26} height={30} rx={8} fill="#7E88A6" />
    {gear && <g fill="#2A2F45"><rect x={20} y={52} width={10} height={50} /><circle cx={25} cy={106} r={14} /><rect x={360} y={50} width={8} height={40} /><circle cx={364} cy={94} r={11} /></g>}
  </g>
);
const Terminal: React.FC<{g: number; alarm?: number; plane?: number}> = ({g, alarm = 0, plane}) => {
  const pk = plane ?? ((g * 0.004) % 1);
  const px = -500 + pk * 2200, py = 1000 - Math.max(0, pk - 0.35) * 900, pr = pk > 0.35 ? -10 : 0;
  return (
    <svg width={1080} height={1920} style={{position: 'absolute'}}>
      <defs>
        <linearGradient id="sky" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stopColor="#1E2A6E" /><stop offset="0.45" stopColor="#6B3F8F" /><stop offset="0.75" stopColor="#E8667A" /><stop offset="1" stopColor="#FFB36B" /></linearGradient>
        <linearGradient id="inter" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stopColor="#1C2C5E" /><stop offset="1" stopColor="#142250" /></linearGradient>
        <linearGradient id="floor" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stopColor="#2B4A86" /><stop offset="1" stopColor="#13234A" /></linearGradient>
        <linearGradient id="glass" x1="0" y1="0" x2="1" y2="1"><stop offset="0" stopColor="#fff" stopOpacity={0.12} /><stop offset="0.5" stopColor="#fff" stopOpacity={0} /><stop offset="1" stopColor="#fff" stopOpacity={0.06} /></linearGradient>
        <clipPath id="winClip"><rect x={0} y={170} width={1080} height={900} /></clipPath>
      </defs>
      <rect width={1080} height={1920} fill="url(#inter)" />
      <g clipPath="url(#winClip)">
        <rect x={0} y={170} width={1080} height={900} fill="url(#sky)" />
        <circle cx={790} cy={900} r={110} fill="#FFD9A0" opacity={0.9} />
        <circle cx={790} cy={900} r={200} fill="#FFD9A0" opacity={0.15} />
        {[[120, 380, 1.2], [620, 300, 0.9], [380, 520, 0.7]].map(([cx, cy, s], i) => (
          <g key={i} transform={`translate(${cx + Math.sin(g / 200 + i) * 30},${cy}) scale(${s})`} opacity={0.35}><ellipse cx={0} cy={0} rx={120} ry={26} fill="#FFC7B0" /><ellipse cx={50} cy={-18} rx={70} ry={26} fill="#FFC7B0" /></g>
        ))}
        {/* skyline + tower */}
        <g fill="#3A2C66">{Array.from({length: 18}).map((_, i) => { const h = 40 + random('sk' + i) * 120; return <rect key={i} x={i * 62} y={960 - h} width={54} height={h} />; })}</g>
        <g fill="#2C2152"><rect x={880} y={700} width={36} height={260} /><path d="M850,700 L946,700 L930,640 L866,640Z" /><rect x={862} y={652} width={72} height={34} fill="#7FD3FF" opacity={0.6} /></g>
        {/* runway */}
        <rect x={0} y={960} width={1080} height={110} fill="#2A2350" />
        {Array.from({length: 14}).map((_, i) => <circle key={i} cx={i * 80 + ((g * 2) % 80)} cy={1010} r={4} fill={i % 2 ? '#FFE27A' : '#7FD3FF'} opacity={0.9} />)}
        <Plane x={px} y={py} s={0.55} r={pr} gear={pk < 0.45} />
        <rect x={0} y={170} width={1080} height={900} fill="url(#glass)" />
      </g>
      {Array.from({length: 6}).map((_, i) => <rect key={i} x={i * 216 - 9} y={170} width={18} height={900} fill="#0F1C44" />)}
      <rect x={0} y={600} width={1080} height={12} fill="#0F1C44" />
      <rect x={0} y={150} width={1080} height={30} fill="#0F1C44" />
      <rect x={0} y={1062} width={1080} height={24} fill="#0F1C44" />
      <rect x={0} y={1086} width={1080} height={834} fill="url(#floor)" />
      <rect x={0} y={1086} width={1080} height={6} fill="#4A6CB0" />
      {Array.from({length: 6}).map((_, i) => <path key={i} d={`M${i * 216},1092 L${i * 216 - 300},1920`} stroke="#ffffff" strokeOpacity={0.05} strokeWidth={4} />)}
      <rect x={0} y={1092} width={1080} height={160} fill="url(#sky)" opacity={0.12} />
      {Array.from({length: 5}).map((_, i) => <ellipse key={i} cx={110 + i * 215} cy={70} rx={72} ry={14} fill="#FFF3D0" opacity={0.9} />)}
      {alarm > 0 && <rect width={1080} height={1920} fill="#FF3B30" opacity={alarm * (0.08 + 0.08 * Math.sin(g / 2.5))} />}
    </svg>
  );
};
const ROWS = [['DL 1824', 'ATLANTA', '6:05P'], ['UA 552', 'CHICAGO', '6:20P'], ['AA 2107', 'DALLAS', '6:45P'], ['B6 418', 'BOSTON', '7:10P'], ['WN 931', 'DENVER', '7:30P'], ['DL 760', 'NEW YORK', '7:55P']];
const CH = 'ABCDEFGHIJKLMNOPRSTUVWXYZ';
const Board: React.FC<{g: number; t: number; x: number; y: number; w: number}> = ({g, t, x, y, w}) => (
  <div style={{position: 'absolute', left: x, top: y, width: w, borderRadius: 26, background: 'linear-gradient(180deg,#0E1733,#0A1128)', border: '6px solid #2C3A6A', boxShadow: '0 40px 90px rgba(0,0,0,.5)', padding: '22px 26px'}}>
    <div style={{display: 'flex', alignItems: 'center', gap: 16, fontFamily: F.t, fontSize: 56, color: C.yel, marginBottom: 12}}>
      <svg width={56} height={56} viewBox="0 0 24 24"><path d="M21 16v-2l-8-5V3.5a1.5 1.5 0 0 0-3 0V9l-8 5v2l8-2.5V19l-2 1.5V22l3.5-1 3.5 1v-1.5L13 19v-5.5z" fill={C.yel} /></svg>
      DEPARTURES
    </div>
    {ROWS.map((r, i) => {
      const at = -34 + i * 7; // flip time in t-space
      const k = t - at;
      const flipping = k >= 0 && k < 8;
      const done = k >= 8;
      const rot = flipping ? Math.sin((k / 8) * Math.PI) * 80 : 0;
      const txt = done ? 'CANCELLED' : flipping ? Array.from({length: 9}).map((_, j) => CH[Math.floor(random('f' + i + j + Math.floor(k)) * CH.length)]).join('') : 'ON TIME';
      const col = done ? C.red : flipping ? '#F5F7FF' : C.grn;
      const blink = done && Math.floor((t + i) / 8) % 2 === 0;
      return (
        <div key={i} style={{display: 'flex', alignItems: 'center', height: 96, borderTop: '2px solid #1E2B55', fontFamily: F.n, fontSize: 62, color: '#E8ECFA', letterSpacing: 2}}>
          <div style={{width: 200}}>{r[0]}</div>
          <div style={{width: 250}}>{r[1]}</div>
          <div style={{flex: 1, display: 'flex', justifyContent: 'flex-end'}}>
            <div style={{minWidth: 300, textAlign: 'center', padding: '2px 14px', borderRadius: 10, background: done ? (blink ? 'rgba(255,59,48,.28)' : 'rgba(255,59,48,.14)') : '#141E40', color: col, transform: `perspective(400px) rotateX(${rot}deg)`, textShadow: done ? '0 0 18px rgba(255,59,48,.8)' : undefined}}>{txt}</div>
          </div>
        </div>
      );
    })}
  </div>
);
const Sign: React.FC<{g: number; t: number; pre?: boolean}> = ({g, t, pre}) => {
  const at = -34, k = t - at;
  const flipping = k >= 0 && k < 9, done = k >= 9;
  const rot = flipping ? Math.sin((k / 9) * Math.PI) * 85 : 0;
  const txt = done ? 'CANCELLED' : flipping ? Array.from({length: 9}).map((_, j) => CH[Math.floor(random('sf' + j + Math.floor(k)) * CH.length)]).join('') : 'ON TIME';
  const blink = done && Math.floor(t / 7) % 2 === 0;
  return (
    <div style={{position: 'absolute', left: 90, top: 190, width: 840, borderRadius: 30, background: 'linear-gradient(180deg,#0E1733,#0A1128)', border: '6px solid #2C3A6A', boxShadow: `0 30px 80px rgba(0,0,0,.5), 0 0 ${done ? 70 : 0}px rgba(255,59,48,.45)`, padding: '20px 30px 26px', transform: `scale(${done ? punch(t, at + 9, 0.06) : 1})`}}>
      <div style={{display: 'flex', alignItems: 'center', justifyContent: 'space-between', fontFamily: F.t, fontSize: 44, color: C.yel}}>
        <span>✈ DEPARTURES · GATE B12</span>
        {pre && <span style={{padding: '2px 16px', borderRadius: 12, background: C.yel, color: OUT, fontSize: 34, opacity: lerp(t, -46, -38, 1, 0)}}>THIS WEEK</span>}
      </div>
      <div style={{fontFamily: F.n, fontSize: 92, color: '#E8ECFA', letterSpacing: 3, marginTop: 4, whiteSpace: 'nowrap'}}>DL 1824 · ATLANTA</div>
      <div style={{marginTop: 10, height: 140, borderRadius: 18, background: done ? (blink ? '#5A0F14' : '#3A0A10') : '#13351F', display: 'flex', alignItems: 'center', justifyContent: 'center', fontFamily: F.n, fontSize: 150, letterSpacing: 8, color: done ? C.red : flipping ? '#F5F7FF' : C.grn, transform: `perspective(600px) rotateX(${rot}deg)`, textShadow: done ? '0 0 30px rgba(255,59,48,.9)' : undefined}}>{txt}</div>
    </div>
  );
};
/* S1 + S11 */
const Hook: React.FC<{g: number; t: number; pre?: boolean}> = ({g, t, pre}) => {
  const shock = t > -30;
  const hits = [-34, -25].map((h) => g - t + h);
  const pk = 0.18 + (t + 80) * 0.0055;
  return (
    <AbsoluteFill>
      <Cam g={t} s={1.02} hits={hits} amp={14}>
        <Terminal g={t + 300} alarm={shock ? lerp(t, -30, -20, 0, 1) : 0} plane={pk} />
        <Sign g={g} t={t} pre={pre} />
        <svg width={1080} height={1920} style={{position: 'absolute'}}>
          <Joe g={t + 200} x={540} y={1262} s={0.98} expr={shock ? 'shock' : 'n'} look={shock ? 0 : 0.6} lookY={shock ? 0 : -0.6} aL={shock ? [150, 20] : [14, 12]} aR={shock ? [150, 20] : [24, 118]} phone={shock ? undefined : 'R'} seed={2} />
        </svg>
      </Cam>
    </AbsoluteFill>
  );
};

/* S2 search */
const Search: React.FC<{g: number}> = ({g}) => {
  const a = T.whatever;
  const q = 'airline customer service number';
  const n = Math.floor(lerp(g, a + 2, T.dont - 4, 0, q.length, Easing.linear));
  const res = sp(g, T.dont - 2);
  const no = sp(g, T.dont, {damping: 12, stiffness: 220, mass: 0.6});
  const eyes = lerp(g, T.number1 - 10, T.number1 + 4, 0, 1);
  return (
    <AbsoluteFill>
      <Bokeh g={g} c1="#3A2C8F" c2="#130F3A" />
      <Cam g={g} s={kf(g, [[a, 1.0], [T.dont, 1.06], [T.line, 1.12]])} hits={[T.dont]} amp={18}>
        <PhoneUI x={470} y={200} w={740} h={1180} s={0.62} o="0 0" r={-2 + Math.sin(g / 30) * 1}>
          <div style={{padding: '90px 40px 0'}}>
            <div style={{fontFamily: F.t, fontSize: 64, color: '#4285F4', textAlign: 'center', marginBottom: 30, letterSpacing: 1}}>Search</div>
            <div style={{height: 104, borderRadius: 52, background: '#fff', boxShadow: '0 6px 24px rgba(20,30,80,.18)', display: 'flex', alignItems: 'center', padding: '0 34px', gap: 18, fontFamily: F.b, fontWeight: 600, fontSize: 32, color: '#1B2240'}}>
              <svg width={40} height={40} viewBox="0 0 24 24"><circle cx={10} cy={10} r={7} stroke="#7A86B0" strokeWidth={2.6} fill="none" /><path d="M15 15l6 6" stroke="#7A86B0" strokeWidth={2.6} strokeLinecap="round" /></svg>
              <span>{q.slice(0, n)}<span style={{opacity: Math.floor(g / 8) % 2 ? 1 : 0, color: '#4285F4'}}>|</span></span>
            </div>
            <div style={{opacity: res, transform: `translateY(${(1 - res) * 60}px)`}}>
              <div style={{marginTop: 40, padding: 28, borderRadius: 28, background: '#FFF7E0', border: '3px solid #FFD60A', position: 'relative'}}>
                <div style={{fontFamily: F.b, fontWeight: 800, fontSize: 24, color: '#1B2240'}}>Sponsored</div>
                <div style={{fontFamily: F.b, fontWeight: 800, fontSize: 38, color: '#1A4FD6', marginTop: 6}}>Airline Customer Service 24/7</div>
                <div style={{fontFamily: F.b, fontWeight: 700, fontSize: 32, color: '#1B2240', marginTop: 10}}>☎ 1 (888) 5•• ••••</div>
                <div style={{position: 'absolute', right: 26, top: 26, display: 'flex', gap: 14, opacity: eyes}}>
                  {[0, 1].map((i) => <div key={i} style={{width: 30, height: 14, borderRadius: 8, background: '#FF3B30', boxShadow: '0 0 16px #FF3B30', transform: `rotate(${i ? -18 : 18}deg)`}} />)}
                </div>
              </div>
              {[0, 1, 2].map((i) => (
                <div key={i} style={{marginTop: 26, padding: '0 10px'}}>
                  <div style={{height: 22, width: 300 + i * 60, borderRadius: 11, background: '#C9D0E8'}} />
                  <div style={{height: 18, width: 520 - i * 40, borderRadius: 9, background: '#E1E6F5', marginTop: 12}} />
                  <div style={{height: 18, width: 440, borderRadius: 9, background: '#E1E6F5', marginTop: 10}} />
                </div>
              ))}
            </div>
          </div>
        </PhoneUI>
        {no > 0 && (
          <svg width={1080} height={1920} style={{position: 'absolute'}}>
            <rect x={478} y={210} width={442} height={712} rx={40} fill="#0B1022" opacity={0.55 * Math.min(1, no * 1.5)} /><g transform={`translate(700,540) scale(${(2 - no) * punch(g, T.dont + 4, 0.06) * 0.66})`} opacity={Math.min(1, no * 1.5)}>
              <circle r={250} fill="none" stroke={C.red} strokeWidth={40} style={{filter: 'drop-shadow(0 0 24px rgba(255,59,48,.8))'}} />
              <path d="M-176,-176 L176,176" stroke={C.red} strokeWidth={40} strokeLinecap="round" />
            </g>
          </svg>
        )}
        <svg width={1080} height={1920} style={{position: 'absolute'}}>
          <Joe g={g} x={235} y={1262} s={1.0} expr={g > T.dont ? 'angry' : 'worry'} look={0.8} lookY={-0.8} tilt={g > T.dont && g < T.dont + 30 ? Math.sin((g - T.dont) / 2.2) * 9 : 6} aR={[60, 110]} aL={[14, 12]} seed={4} />
        </svg>
      </Cam>
    </AbsoluteFill>
  );
};

/* S3a gate queue */
const Person: React.FC<{x: number; y: number; s: number; c: string; seed: number; g: number}> = ({x, y, s, c, seed, g}) => {
  const b = Math.sin(g / 14 + seed) * 3;
  const hair = ['#2A1A12', '#6B3E22', '#C9A26B', '#1B1B2B'][seed % 4];
  return (
    <g transform={`translate(${x},${y + b}) scale(${s})`}>
      <ellipse cx={0} cy={4 - b} rx={70} ry={12} fill="#000" opacity={0.25} />
      <path d="M-30,0 L-26,-150 M30,0 L26,-150" stroke="#1C2850" strokeWidth={34} strokeLinecap="round" />
      <path d="M-70,-150 Q-74,-330 0,-336 Q74,-330 70,-150 Z" fill={c} stroke={OUT} strokeWidth={6} />
      <circle cx={0} cy={-400} r={70} fill={['#F4C29C', '#C88A5E', '#8A5634', '#F2D2B6'][seed % 4]} stroke={OUT} strokeWidth={6} />
      <path d="M-70,-410 Q-60,-480 0,-476 Q60,-480 70,-410 Q40,-440 -70,-410Z" fill={hair} />
      {seed % 3 === 0 && <rect x={40} y={-260} width={70} height={90} rx={12} fill="#3A2C66" stroke={OUT} strokeWidth={5} />}
    </g>
  );
};
const Gate: React.FC<{g: number}> = ({g}) => {
  const a = T.line;
  const pan = lerp(g, a, T.search + 2, 0, -1460, Easing.inOut(Easing.cubic));
  const cols = ['#7C5CFF', '#14B8A6', '#F97316', '#EC4899', '#64748B', '#22C55E', '#EAB308'];
  return (
    <AbsoluteFill style={{background: '#13234A'}}>
      <Cam g={g} s={1.02}>
        <svg width={1080} height={1920} style={{position: 'absolute'}}>
          <defs><linearGradient id="sky2" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stopColor="#2A1F5C" /><stop offset="0.7" stopColor="#B04D7C" /><stop offset="1" stopColor="#FF9A62" /></linearGradient></defs>
          <g transform={`translate(${pan * 0.35},0)`}>
            <rect x={-200} y={180} width={2600} height={760} fill="url(#sky2)" />
            {Array.from({length: 16}).map((_, i) => <rect key={i} x={-200 + i * 170} y={180} width={18} height={760} fill="#0E1A3A" />)}
            <Plane x={1000 + Math.sin(g / 30) * 4} y={850} s={0.75} gear />
          </g>
          <rect x={0} y={940} width={1080} height={980} fill="#1B2F5E" />
          <rect x={0} y={940} width={1080} height={10} fill="#3A5A9A" />
        </svg>
        <div style={{position: 'absolute', left: 120 + pan * 0.6, top: 300, padding: '20px 34px', borderRadius: 22, background: '#0B1530', border: '5px solid #2C3A6A', fontFamily: F.n, fontSize: 80, color: '#E8ECFA', display: 'flex', gap: 30, alignItems: 'center'}}>
          GATE B12 <span style={{color: C.red, textShadow: '0 0 18px rgba(255,59,48,.8)', opacity: Math.floor(g / 9) % 2 ? 1 : 0.6}}>CANCELLED</span>
        </div>
        <svg width={1080} height={1920} style={{position: 'absolute'}}>
          <g transform={`translate(${pan},0)`}>
            <rect x={40} y={1080} width={300} height={170} rx={20} fill="#2C3A6A" stroke={OUT} strokeWidth={6} />
            {Array.from({length: 9}).map((_, i) => <Person key={i} g={g} x={330 + i * 170} y={1262} s={0.88} c={cols[i % cols.length]} seed={i + 1} />)}
          </g>
          <Joe g={g} x={2100 + pan} y={1262} s={0.98} expr="worry" look={-1} lookY={-0.3} seed={5} walk={g < a + 30 ? g * 0.4 : undefined} />
        </svg>
      </Cam>
    </AbsoluteFill>
  );
};

/* S3b search on phone + tap + calling */
const Dial: React.FC<{g: number}> = ({g}) => {
  const a = T.search;
  const tapAt = T.tap + 4;
  const calling = g >= tapAt + 6;
  const pop = sp(g, a + 2);
  return (
    <AbsoluteFill>
      <Bokeh g={g} c1="#24407E" c2="#0F1A3A" dots={['#3B82F6', '#22D3EE', '#FFD60A', '#7C5CFF']} />
      <Cam g={g} s={kf(g, [[a, 1.0], [T.tap, 1.05], [T.thank, 1.08]])} hits={[tapAt]} amp={6}>
        <svg width={1080} height={1920} style={{position: 'absolute'}}>
          <Joe g={g} x={235} y={1262} s={1.02} expr={calling ? 'n' : 'think'} look={1} lookY={-0.6} aR={calling ? [40, 140] : [26, 118]} phone={calling ? 'ear' : 'R'} seed={6} />
        </svg>
        <PhoneUI x={500} y={330} w={500} h={860} s={pop * 0.86} o="0 0" r={3}>
          {!calling ? (
            <div style={{padding: '80px 28px 0'}}>
              <div style={{height: 70, borderRadius: 35, background: '#fff', boxShadow: '0 4px 16px rgba(20,30,80,.15)', display: 'flex', alignItems: 'center', padding: '0 22px', fontFamily: F.b, fontWeight: 600, fontSize: 22, color: '#1B2240'}}>airline customer service…</div>
              <div style={{marginTop: 26, padding: 22, borderRadius: 24, background: '#FFF7E0', border: '3px solid #FFD60A', transform: `scale(${1 + 0.03 * Math.sin(g / 4)})`}}>
                <div style={{fontFamily: F.b, fontWeight: 800, fontSize: 18, color: '#1B2240'}}>Sponsored · #1</div>
                <div style={{fontFamily: F.b, fontWeight: 800, fontSize: 28, color: '#1A4FD6'}}>Airline Customer Service</div>
                <div style={{marginTop: 16, height: 78, borderRadius: 40, background: C.grn, display: 'flex', alignItems: 'center', justifyContent: 'center', fontFamily: F.t, fontSize: 40, color: '#fff', transform: `scale(${g >= tapAt && g < tapAt + 4 ? 0.9 : 1})`}}>☎ CALL NOW</div>
              </div>
              {[0, 1, 2, 3].map((i) => <div key={i} style={{marginTop: 22}}><div style={{height: 18, width: 260 + i * 30, borderRadius: 9, background: '#C9D0E8'}} /><div style={{height: 14, width: 380, borderRadius: 7, background: '#E1E6F5', marginTop: 10}} /></div>)}
            </div>
          ) : (
            <div style={{height: '100%', background: 'linear-gradient(180deg,#1F3B7A,#0F1A3A)', display: 'flex', flexDirection: 'column', alignItems: 'center', paddingTop: 150}}>
              <div style={{position: 'relative', width: 200, height: 200}}>
                {[0, 1, 2].map((i) => { const k = ((g - tapAt + i * 10) % 30) / 30; return <div key={i} style={{position: 'absolute', left: 100 - 100 * (1 + k), top: 100 - 100 * (1 + k), width: 200 * (1 + k), height: 200 * (1 + k), borderRadius: '50%', border: '4px solid #7CC4FF', opacity: 1 - k}} />; })}
                <div style={{position: 'absolute', inset: 0, borderRadius: 100, background: '#3B82F6', display: 'flex', alignItems: 'center', justifyContent: 'center', fontSize: 90}}>☎</div>
              </div>
              <div style={{marginTop: 70, fontFamily: F.t, fontSize: 46, color: '#fff'}}>Calling…</div>
              <div style={{fontFamily: F.b, fontWeight: 600, fontSize: 26, color: '#9FB3E8', marginTop: 10}}>1 (888) 5•• ••••</div>
            </div>
          )}
          {g >= tapAt && g < tapAt + 14 && <div style={{position: 'absolute', left: 236 - lerp(g, tapAt, tapAt + 14, 0, 260), top: 300 - lerp(g, tapAt, tapAt + 14, 0, 260), width: lerp(g, tapAt, tapAt + 14, 0, 520), height: lerp(g, tapAt, tapAt + 14, 0, 520), borderRadius: '50%', border: '8px solid rgba(34,197,94,.6)', opacity: lerp(g, tapAt, tapAt + 14, 1, 0)}} />}
        </PhoneUI>
        {g >= tapAt - 6 && g < tapAt + 8 && (
          <svg width={1080} height={1920} style={{position: 'absolute'}}>
            <g transform={`translate(${712 + lerp(g, tapAt - 6, tapAt, 120, 0)},${642 + lerp(g, tapAt - 6, tapAt, 160, 0)})`}><circle r={34} fill="#F4C29C" stroke={OUT} strokeWidth={7} /><rect x={-18} y={0} width={36} height={130} rx={18} fill="#F4C29C" stroke={OUT} strokeWidth={7} /></g>
          </svg>
        )}
      </Cam>
      <Poll g={g} at={T.search + 10} />
    </AbsoluteFill>
  );
};

const Poll: React.FC<{g: number; at: number}> = ({g, at}) => {
  const p = sp(g, at, {damping: 12, stiffness: 160, mass: 0.7});
  if (p <= 0) return null;
  const fill = lerp(g, at + 20, at + 50, 0, 1);
  return (
    <div style={{position: 'absolute', left: 60, top: 190, width: 420, padding: '22px 24px', borderRadius: 30, background: '#fff', boxShadow: '0 20px 50px rgba(0,0,0,.4)', transform: `rotate(-4deg) scale(${p})`, transformOrigin: 'left top', border: '5px solid ' + C.yel}}>
      <div style={{fontFamily: "'Archivo Black'", fontSize: 34, color: OUT, lineHeight: 1.1}}>Would YOU call it?</div>
      {[['YES', 73, C.blu], ['NO', 27, '#9AA6CC']].map(([l, v, c], i) => (
        <div key={i} style={{marginTop: 14, position: 'relative', height: 62, borderRadius: 16, background: '#EEF1FA', overflow: 'hidden'}}>
          <div style={{position: 'absolute', left: 0, top: 0, bottom: 0, width: `${(v as number) * fill}%`, background: c as string, opacity: 0.85}} />
          <div style={{position: 'absolute', left: 18, right: 18, top: 0, bottom: 0, display: 'flex', alignItems: 'center', justifyContent: 'space-between', fontFamily: "'Archivo Black'", fontSize: 30, color: OUT}}><span>{l}</span><span>{Math.round((v as number) * fill)}%</span></div>
        </div>
      ))}
    </div>
  );
};
const CTA: React.FC<{g: number; at: number}> = ({g, at}) => {
  const p = sp(g, at, {damping: 11, stiffness: 170, mass: 0.7});
  if (p <= 0) return null;
  return (
    <div style={{position: 'absolute', left: 60, top: 200, width: 410, padding: '22px 26px', borderRadius: 30, background: C.yel, boxShadow: '0 20px 50px rgba(0,0,0,.35)', transform: `rotate(-4deg) scale(${p * (1 + 0.03 * Math.sin(g / 4))})`, transformOrigin: 'left top', border: '5px solid ' + OUT}}>
      <div style={{fontFamily: "'Archivo Black'", fontSize: 36, color: OUT, lineHeight: 1.15}}>SEND THIS to someone flying this week ✈</div>
    </div>
  );
};

/* S4 call: split */
const Agent: React.FC<{g: number; glitch?: boolean}> = ({g, glitch}) => (
  <svg width={420} height={420} viewBox="-210 -210 420 420">
    <circle r={200} fill="#DCEBFF" />
    <path d="M-150,210 Q-150,80 0,80 Q150,80 150,210Z" fill="#1A4FD6" stroke={OUT} strokeWidth={8} />
    <path d="M-30,84 L0,150 L30,84Z" fill="#fff" stroke={OUT} strokeWidth={5} />
    <circle cx={0} cy={-30} r={100} fill="#F4C29C" stroke={OUT} strokeWidth={8} />
    <path d="M-100,-50 Q-96,-140 0,-136 Q96,-140 100,-50 Q70,-100 -100,-50Z" fill="#3A2A22" />
    <g fill={OUT}><circle cx={-36} cy={-30} r={12} /><circle cx={36} cy={-30} r={12} /></g>
    <path d="M-40,20 Q0,56 40,20" stroke={OUT} strokeWidth={9} fill="none" strokeLinecap="round" />
    <path d="M-104,-30 C-104,-150 104,-150 104,-30" stroke="#1E2233" strokeWidth={12} fill="none" />
    <rect x={-120} y={-50} width={28} height={50} rx={12} fill="#2A2F45" />
    <path d="M-106,0 Q-90,50 -30,46" stroke="#2A2F45" strokeWidth={7} fill="none" />
    {glitch && <g><rect x={-200} y={-60} width={400} height={50} fill="#FF3B30" opacity={0.5} /><path d="M-60,-40 L-20,-26 L-24,-16 Q-50,-16 -60,-40Z M60,-40 L20,-26 L24,-16 Q50,-16 60,-40Z" fill="#FFE14D" /></g>}
  </svg>
);
const Call: React.FC<{g: number}> = ({g}) => {
  const a = T.thank - 6;
  const ws = WS.filter((w) => w.s >= 11.2 && w.s < 13.5);
  const chips = [{at: T.calm, t: 'CALM'}, {at: T.fast, t: 'FAST'}, {at: T.sounds, t: 'SOUNDS OFFICIAL'}];
  const happy = g > T.calm;
  const gl = (g > T.sounds + 22 && g < T.sounds + 25) || (g > T.airline1 + 4 && g < T.airline1 + 6);
  return (
    <AbsoluteFill style={{background: '#0F1A3A'}}>
      <Cam g={g} s={1.0}>
        <div style={{position: 'absolute', left: 40, top: 200, width: 1000, height: 520, borderRadius: 40, overflow: 'hidden', border: '5px solid #2C3A6A', transform: `translateY(${(1 - sp(g, a)) * -700}px)`}}>
          <Terminal g={g + 600} />
          <svg width={1000} height={560} viewBox="40 1020 1000 520" style={{position: 'absolute', left: 0, top: 0}}><Joe g={g} x={330} y={1840} s={1.25} expr={happy ? 'happy' : 'n'} look={0.6} aR={[40, 140]} phone="ear" seed={7} /></svg>
          <div style={{position: 'absolute', left: 24, top: 20, padding: '8px 20px', borderRadius: 14, background: C.blu, fontFamily: F.t, fontSize: 36, color: '#fff'}}>YOU</div>
        </div>
        <div style={{position: 'absolute', left: 40, top: 750, width: 1000, height: 520, borderRadius: 40, overflow: 'hidden', border: '5px solid #2C6AD6', background: 'linear-gradient(160deg,#EAF3FF,#C9DDFF)', transform: `translateY(${(1 - sp(g, a + 4)) * 900}px)`}}>
          <div style={{position: 'absolute', left: 30, top: 60, transform: `scale(${0.9 + 0.02 * Math.sin(g / 5)})`}}><Agent g={g} glitch={gl} /></div>
          <div style={{position: 'absolute', left: 24, top: 20, padding: '8px 20px', borderRadius: 14, background: '#1A4FD6', fontFamily: F.t, fontSize: 36, color: '#fff'}}>"AIRLINE" AGENT ✓</div>
          <div style={{position: 'absolute', left: 440, top: 70, width: 440, minHeight: 150, padding: '26px 30px', borderRadius: 34, borderBottomLeftRadius: 8, background: '#fff', boxShadow: '0 14px 34px rgba(26,79,214,.25)', fontFamily: F.b, fontWeight: 800, fontSize: 40, color: '#1B2240', lineHeight: 1.2, transform: `scale(${sp(g, T.thank)})`, transformOrigin: 'left bottom'}}>
            {ws.map((w, i) => <span key={i} style={{opacity: g >= w.s * FPS - 1 ? 1 : 0.12}}>{w.w.replace(/,$/, i === 2 ? ',' : ',').replace('calling,', 'calling!')} </span>)}
          </div>
          <div style={{position: 'absolute', left: 440, top: 340, display: 'flex', flexWrap: 'wrap', gap: 14, width: 460}}>
            {chips.map((c, i) => { const p = sp(g, c.at); return p > 0 && <div key={i} style={{padding: '12px 24px', borderRadius: 40, background: C.grn, fontFamily: F.t, fontSize: 40, color: '#fff', transform: `scale(${p})`, boxShadow: '0 8px 20px rgba(34,197,94,.4)'}}>✓ {c.t}</div>; })}
          </div>
        </div>
      </Cam>
    </AbsoluteFill>
  );
};

/* S5 fee */
const Fee: React.FC<{g: number}> = ({g}) => {
  const a = T.fee;
  const digits = '4821 7730 5519 0042';
  const n = Math.floor(lerp(g, T.feeW + 6, T.card, 0, digits.length, Easing.linear));
  const red = g >= T.card;
  const hb = red ? 1 + 0.03 * Math.abs(Math.sin((g - T.card) / 3)) : 1;
  return (
    <AbsoluteFill>
      <Bokeh g={g} c1={red ? '#5A1F4A' : '#2A3A8F'} c2="#120F33" dots={['#FF5FA2', '#7C5CFF', '#FF3B30', '#3B82F6']} />
      <Cam g={g} s={kf(g, [[a, 1.0], [T.card, 1.1], [T.worst, 1.16]], Easing.inOut(Easing.quad))} ox="50% 62%" hits={[T.card + 2]} amp={6}>
        <PhoneUI x={455} y={195} w={740} h={1180} s={0.63} o="0 0" r={-1} glow={red ? 'rgba(255,59,48,.55)' : undefined}>
          <div style={{padding: '96px 44px 0', fontFamily: F.b}}>
            <div style={{fontWeight: 800, fontSize: 30, color: '#7A86B0', letterSpacing: 3}}>REBOOKING</div>
            <div style={{fontWeight: 900, fontSize: 54, color: '#1B2240', marginTop: 6}}>New flight: tonight 9:40P</div>
            <div style={{marginTop: 40, padding: 30, borderRadius: 28, background: '#FFF1F0', border: '3px solid #FFB3AE', transform: `scale(${sp(g, a + 2)})`}}>
              <div style={{fontWeight: 700, fontSize: 30, color: '#7A86B0'}}>Change fee</div>
              <div style={{fontFamily: F.t, fontSize: 110, color: '#1B2240', lineHeight: 1.1}}>$249<span style={{fontSize: 60}}>.00</span></div>
              <div style={{fontWeight: 700, fontSize: 26, color: '#E3342A'}}>"just a small fee" ✓</div>
            </div>
            <div style={{marginTop: 34, fontWeight: 800, fontSize: 28, color: '#7A86B0', letterSpacing: 2}}>CARD NUMBER</div>
            <div style={{marginTop: 12, height: 110, borderRadius: 24, border: `5px solid ${red ? C.red : '#C9D0E8'}`, display: 'flex', alignItems: 'center', padding: '0 30px', fontFamily: F.n, fontSize: 60, letterSpacing: 2, whiteSpace: 'nowrap', overflow: 'hidden', color: red ? C.red : '#1B2240', background: red ? '#FFF1F0' : '#fff', transform: `scale(${hb})`, boxShadow: red ? '0 0 40px rgba(255,59,48,.5)' : undefined}}>
              {digits.slice(0, n) || <span style={{color: '#C9D0E8'}}>•••• •••• •••• ••••</span>}
            </div>
            <div style={{marginTop: 30, height: 110, borderRadius: 55, background: '#1A4FD6', display: 'flex', alignItems: 'center', justifyContent: 'center', fontFamily: F.t, fontSize: 52, color: '#fff'}}>PAY $249.00</div>
          </div>
        </PhoneUI>
        <svg width={1080} height={1920} style={{position: 'absolute'}}>
          <Joe g={g} x={235} y={1262} s={1.0} expr={red ? 'worry' : 'happy'} look={0.8} lookY={-0.8} aR={[60, 110]} seed={8} />
        </svg>
      </Cam>
    </AbsoluteFill>
  );
};

/* S6 reveal */
const CallCenter: React.FC<{g: number}> = ({g}) => (
  <AbsoluteFill style={{background: 'radial-gradient(circle at 50% 40%, #6B1530 0%, #2A0A1E 55%, #14081A 100%)'}}>
    <svg width={1080} height={1920} style={{position: 'absolute'}}>
      <g transform={`rotate(${g * 4} 540 120)`} opacity={0.35}><path d="M540,120 L-200,1400 L200,1400Z" fill="#FF3B30" /><path d="M540,120 L1280,1400 L880,1400Z" fill="#FF3B30" /></g>
      {Array.from({length: 4}).map((_, r) => Array.from({length: 5}).map((_, c) => {
        const x = 40 + c * 210 + (r % 2) * 60, y = 330 + r * 150;
        return <g key={r + '-' + c} opacity={0.35 + r * 0.12}><rect x={x} y={y} width={150} height={96} rx={10} fill="#1E0F24" stroke="#5A1A2E" strokeWidth={4} /><rect x={x + 10} y={y + 10} width={130} height={60} rx={6} fill={random('m' + r + c) > 0.5 ? '#3B82F6' : '#FF6B60'} opacity={0.6 + 0.3 * Math.sin(g / 6 + r + c)} /></g>;
      }))}
      <rect y={1240} width={1080} height={680} fill="#1A0A18" />
      <rect x={60} y={1180} width={960} height={80} rx={16} fill="#2E1226" stroke="#5A1A2E" strokeWidth={5} />
    </svg>
  </AbsoluteFill>
);
const Reveal: React.FC<{g: number}> = ({g}) => {
  const a = T.worst;
  const tear = lerp(g, a + 2, a + 14, 0, 1, Easing.in(Easing.cubic));
  const rv = lerp(g, a + 8, a + 22, 0, 1);
  return (
    <AbsoluteFill>
      <CallCenter g={g} />
      <Cam g={g} s={lerp(g, a, T.thatnum + 4, 1.0, 1.1, Easing.linear)} hits={[a, a + 10]} amp={20} ox="50% 55%">
        <svg width={1080} height={1920} style={{position: 'absolute'}}>
          <Hood g={g} x={540} y={1255} s={1.35} expr={rv > 0.6 ? 'evil' : 'hidden'} reveal={rv} headset aL={[30, 80]} aR={[40, 140]} tilt={Math.sin(g / 3) * 3 * rv} />
        </svg>
        {tear < 1 && (
          <>
            <div style={{position: 'absolute', left: 140, top: 300, width: 800, height: 800, transform: `translate(${-tear * 900}px,${tear * 200}px) rotate(${-tear * 40}deg)`, clipPath: 'polygon(0 0, 55% 0, 45% 100%, 0 100%)', opacity: 1}}>
              <div style={{position: 'absolute', inset: 0, borderRadius: 60, background: 'linear-gradient(160deg,#EAF3FF,#C9DDFF)', display: 'flex', alignItems: 'center', justifyContent: 'center'}}><div style={{transform: 'scale(1.7)'}}><Agent g={g} glitch={g > a} /></div></div>
            </div>
            <div style={{position: 'absolute', left: 140, top: 300, width: 800, height: 800, transform: `translate(${tear * 900}px,${tear * 260}px) rotate(${tear * 40}deg)`, clipPath: 'polygon(55% 0, 100% 0, 100% 100%, 45% 100%)'}}>
              <div style={{position: 'absolute', inset: 0, borderRadius: 60, background: 'linear-gradient(160deg,#EAF3FF,#C9DDFF)', display: 'flex', alignItems: 'center', justifyContent: 'center'}}><div style={{transform: 'scale(1.7)'}}><Agent g={g} glitch={g > a} /></div></div>
            </div>
          </>
        )}
      </Cam>
    </AbsoluteFill>
  );
};

/* S7 never the airline: label peel */
const Never: React.FC<{g: number}> = ({g}) => {
  const a = T.thatnum;
  const peel = lerp(g, T.never - 2, T.never + 12, 0, 1, Easing.inOut(Easing.cubic));
  return (
    <AbsoluteFill>
      <CallCenter g={g} />
      <Cam g={g} s={1.02} hits={[T.never + 10]} amp={10}>
        <svg width={1080} height={1920} style={{position: 'absolute'}}>
          <Hood g={g} x={190} y={1255} s={0.78} expr="smile" headset talk aL={[20, 40]} aR={[40, 140]} />
          <Hood g={g + 40} x={890} y={1255} s={0.78} expr="smile" headset talk flip aL={[20, 40]} aR={[40, 140]} />
          <Hood g={g + 80} x={540} y={1262} s={0.98} expr="evil" headset aL={[150, 20]} aR={[150, 20]} />
        </svg>
        <div style={{position: 'absolute', left: 110, top: 230, width: 860, height: 300, transform: `scale(${sp(g, a)}) rotate(-2deg)`}}>
          <div style={{position: 'absolute', inset: 0, borderRadius: 34, background: '#2A0A14', border: `6px solid ${C.red}`, display: 'flex', flexDirection: 'column', alignItems: 'center', justifyContent: 'center', boxShadow: '0 0 60px rgba(255,59,48,.5)'}}>
            <div style={{fontFamily: F.t, fontSize: 92, color: C.red, lineHeight: 1}}>SCAM CALL CENTER</div>
            <div style={{fontFamily: F.b, fontWeight: 800, fontSize: 34, color: '#FFB3AE', marginTop: 10}}>☎ 1 (888) 5•• ••••</div>
          </div>
          <div style={{position: 'absolute', inset: 0, borderRadius: 34, background: '#FFF7E0', border: '6px solid #FFD60A', display: 'flex', flexDirection: 'column', alignItems: 'center', justifyContent: 'center', transformOrigin: '0% 0%', transform: `perspective(1600px) rotateY(${-peel * 100}deg)`, opacity: peel > 0.95 ? 0 : 1, boxShadow: '0 20px 40px rgba(0,0,0,.4)'}}>
            <div style={{fontFamily: F.b, fontWeight: 800, fontSize: 30, color: '#1B2240'}}>Sponsored · #1</div>
            <div style={{fontFamily: F.t, fontSize: 70, color: '#1A4FD6'}}>Airline Customer Service</div>
          </div>
        </div>
      </Cam>
    </AbsoluteFill>
  );
};

/* S8 pay to be top + wait */
const Rank: React.FC<{g: number}> = ({g}) => {
  const a = T.scammers;
  const up = lerp(g, T.topres - 6, T.topres + 8, 0, 1, Easing.inOut(Easing.back(1.4)));
  const bag = lerp(g, a + 4, T.topres - 6, 0, 1, Easing.in(Easing.quad));
  const rows = [{t: 'Delta · Official site', c: '#1B2240'}, {t: 'United · Contact us', c: '#1B2240'}, {t: 'American · Help', c: '#1B2240'}];
  return (
    <AbsoluteFill>
      <Bokeh g={g} c1="#2E2F8F" c2="#120F33" />
      <Cam g={g} s={1.03} hits={[T.topres + 6]} amp={8}>
        <div style={{position: 'absolute', left: 50, top: 200, width: 620, height: 940, borderRadius: 44, background: '#F5F7FF', boxShadow: '0 40px 100px rgba(0,0,0,.45)', padding: '40px 40px', transform: `scale(${sp(g, a - 4)})`}}>
          <div style={{fontFamily: F.t, fontSize: 54, color: '#4285F4'}}>Search results</div>
          {rows.map((r, i) => (
            <div key={i} style={{position: 'absolute', left: 40, right: 40, top: 160 + (i + up) * 190 - (i === 0 ? 0 : 0), height: 160, borderRadius: 28, background: '#fff', border: '3px solid #DCE2F2', padding: '24px 30px', fontFamily: F.b}}>
              <div style={{fontWeight: 700, fontSize: 24, color: '#7A86B0'}}>#{i + 1 + (up > 0.5 ? 1 : 0)} · official</div>
              <div style={{fontWeight: 800, fontSize: 40, color: r.c}}>{r.t}</div>
            </div>
          ))}
          <div style={{position: 'absolute', left: 40, right: 40, top: 160 + (3 - up * 3) * 190, height: 160, borderRadius: 28, background: '#FFF7E0', border: '5px solid #FFD60A', padding: '24px 30px', fontFamily: F.b, boxShadow: up > 0.5 ? '0 0 50px rgba(255,214,10,.7)' : undefined, zIndex: 2}}>
            <div style={{fontWeight: 800, fontSize: 24, color: '#E3342A'}}>{up > 0.5 ? '#1 · Sponsored' : '#4 · Sponsored'}</div>
            <div style={{fontWeight: 800, fontSize: 40, color: '#1A4FD6'}}>Airline Customer Service</div>
          </div>
        </div>
        <svg width={1080} height={1920} style={{position: 'absolute'}}>
          {bag < 1 && g >= a + 4 && (
            <g transform={`translate(${520},${-120 + bag * 980}) rotate(${bag * 30})`}>
              <path d="M-70,-40 Q-100,90 0,100 Q100,90 70,-40 Q40,-70 0,-70 Q-40,-70 -70,-40Z" fill="#2FAE5A" stroke={OUT} strokeWidth={8} />
              <path d="M-30,-70 L-46,-104 L46,-104 L30,-70Z" fill="#2FAE5A" stroke={OUT} strokeWidth={8} />
              <text y={46} textAnchor="middle" fontFamily={F.t} fontSize={90} fill="#fff">$</text>
            </g>
          )}
          {g >= T.topres - 4 && Array.from({length: 10}).map((_, i) => { const k = lerp(g, T.topres - 4, T.topres + 18, 0, 1); return <text key={i} x={540 + Math.cos(i) * 400 * k} y={500 + Math.sin(i * 1.7) * 300 * k} fontFamily={F.t} fontSize={70} fill="#2FAE5A" opacity={1 - k}>$</text>; })}
          <Hood g={g} x={850} y={1262} s={0.92} flip expr="evil" aL={[20, 20]} aR={[150, 20]} />
        </svg>
      </Cam>
    </AbsoluteFill>
  );
};
const Wait: React.FC<{g: number}> = ({g}) => {
  const a = T.wait;
  const t = g - T.flights + 34;
  return (
    <AbsoluteFill>
      <CallCenter g={g} />
      <Cam g={g} s={lerp(g, a, T.real, 1.0, 1.06)}>
        <div style={{position: 'absolute', left: 230, top: 195, transform: 'scale(0.62)', transformOrigin: '0 0'}}><Board g={g} t={t} x={0} y={0} w={1000} /></div>
        <svg width={1080} height={1920} style={{position: 'absolute'}}>
          <rect x={360} y={1060} width={360} height={34} rx={16} fill="#3A1A30" stroke={OUT} strokeWidth={6} />
          <rect x={525} y={1094} width={30} height={160} fill="#2A1226" />
          <Hood g={g} x={540} y={1262} s={0.86} expr={t > -20 ? 'evil' : 'smile'} headset aL={[160, 60]} aR={[160, 60]} tilt={-6} lean={-10} />
          {t > -30 && [0, 1, 2, 3].map((i) => { const k = ((g + i * 9) % 26) / 26; const p = [[130, 760], [950, 760], [140, 1060], [940, 1060]][i]; return <g key={i} transform={`translate(${p[0]},${p[1]}) rotate(${Math.sin(g * 1.5 + i) * 14}) scale(${0.9 + 0.2 * k})`}><PhoneProp x={0} y={0} r={0} s={1.3} glow="#FF9A92" /><circle r={60 + 40 * k} fill="none" stroke="#FF9A92" strokeWidth={5} opacity={1 - k} /></g>; })}
        </svg>
      </Cam>
    </AbsoluteFill>
  );
};

/* S9 free */
const Free: React.FC<{g: number}> = ({g}) => {
  const a = T.real;
  const slide = sp(g, a + 2, {damping: 14, stiffness: 120, mass: 0.9});
  return (
    <AbsoluteFill style={{background: 'radial-gradient(circle at 50% 35%, #2BC4B6 0%, #0E6E86 55%, #0B3A5C 100%)'}}>
      <Grid g={g} />
      <Cam g={g} s={1.02} hits={[T.free + 2]} amp={12}>
        <div style={{position: 'absolute', left: 110, top: 190, width: 840, height: 460, borderRadius: 40, background: '#fff', boxShadow: '0 40px 100px rgba(0,0,0,.35)', transform: `translateY(${(1 - slide) * -900}px) rotate(-3deg)`, overflow: 'hidden', fontFamily: F.b}}>
          <div style={{height: 120, background: '#1A4FD6', display: 'flex', alignItems: 'center', padding: '0 40px', gap: 20, fontFamily: F.t, fontSize: 46, color: '#fff', whiteSpace: 'nowrap'}}>✈ REAL AIRLINE · BOARDING PASS</div>
          <div style={{padding: '22px 40px', display: 'flex', justifyContent: 'space-between'}}>
            <div><div style={{fontWeight: 700, fontSize: 26, color: '#7A86B0'}}>NEW FLIGHT</div><div style={{fontFamily: F.n, fontSize: 96, color: '#1B2240'}}>JFK → ATL</div></div>
            <div style={{textAlign: 'right'}}><div style={{fontWeight: 700, fontSize: 26, color: '#7A86B0'}}>STATUS</div><div style={{fontFamily: F.n, fontSize: 80, color: C.grn}}>CONFIRMED</div></div>
          </div>
          <div style={{margin: '0 40px', borderTop: '4px dashed #DCE2F2', paddingTop: 26, display: 'flex', justifyContent: 'space-between', alignItems: 'center'}}>
            <div style={{fontWeight: 800, fontSize: 40, color: '#1B2240'}}>Change fee</div>
            {g >= T.free ? <div style={{fontFamily: F.t, fontSize: 96, color: '#fff', background: C.grn, padding: '0 30px', borderRadius: 20, transform: `rotate(-4deg) scale(${sp(g, T.free, {damping: 9, stiffness: 220, mass: 0.6})})`, boxShadow: '0 0 40px rgba(34,197,94,.7)'}}>FREE</div> : <div style={{fontFamily: F.n, fontSize: 100, color: C.grn}}>$0.00</div>}
          </div>
        </div>
        <svg width={1080} height={1920} style={{position: 'absolute'}}>
          <Joe g={g} x={540} y={1262} s={0.95} expr={g > T.rebooks ? 'angry' : 'shock'} look={0.6} lookY={-0.7} aL={[150, 20]} aR={[150, 20]} seed={9} />
        </svg>
      </Cam>
    </AbsoluteFill>
  );
};
const Grid: React.FC<{g: number; col?: string}> = ({g, col = '#ffffff'}) => (
  <svg width={1080} height={1920} style={{position: 'absolute'}}>
    <defs><pattern id={'gp' + col} width={90} height={90} patternUnits="userSpaceOnUse" patternTransform={`translate(0,${(g * 0.8) % 90})`}><path d="M90 0H0V90" fill="none" stroke={col} strokeOpacity={0.08} strokeWidth={2} /></pattern></defs>
    <rect width={1080} height={1920} fill={`url(#gp${col})`} />
  </svg>
);

/* S10 app */
const App: React.FC<{g: number}> = ({g}) => {
  const a = T.only;
  const tapAt = T.app - 6;
  const ok = g >= tapAt + 4;
  return (
    <AbsoluteFill style={{background: 'radial-gradient(circle at 50% 35%, #34D399 0%, #0E8F6E 50%, #0B3A4C 100%)'}}>
      <Grid g={g} />
      <Cam g={g} s={kf(g, [[a, 1.0], [T.app, 1.05]])} hits={[tapAt + 4]} amp={6}>
        <PhoneUI x={500} y={200} w={600} h={1020} s={0.72} o="0 0" r={2} glow="rgba(34,197,94,.55)">
          <div style={{height: '100%', background: 'linear-gradient(180deg,#1A4FD6 0%,#1A4FD6 28%,#F5F7FF 28%)', fontFamily: F.b, padding: '90px 34px 0'}}>
            <div style={{display: 'flex', alignItems: 'center', gap: 16, fontFamily: F.t, fontSize: 48, color: '#fff'}}>✈ Your Airline</div>
            <div style={{fontWeight: 700, fontSize: 26, color: '#BFD3FF', marginTop: 4}}>OFFICIAL APP</div>
            <div style={{marginTop: 70, padding: 26, borderRadius: 26, background: '#fff', boxShadow: '0 10px 30px rgba(20,30,80,.15)'}}>
              <div style={{fontWeight: 700, fontSize: 24, color: '#7A86B0'}}>MY TRIP</div>
              <div style={{fontFamily: F.n, fontSize: 70, color: '#1B2240'}}>JFK → ATL</div>
            </div>
            <div style={{marginTop: 30, height: 120, borderRadius: 60, background: ok ? C.grn : '#1A4FD6', display: 'flex', alignItems: 'center', justifyContent: 'center', fontFamily: F.t, fontSize: 48, color: '#fff', transform: `scale(${(g >= tapAt && g < tapAt + 4 ? 0.92 : 1) * (1 + 0.03 * Math.sin(g / 4))})`, boxShadow: `0 0 50px ${ok ? 'rgba(34,197,94,.7)' : 'rgba(26,79,214,.6)'}`}}>{ok ? '✓ REAL NUMBER' : '☎ CONTACT US'}</div>
            <div style={{marginTop: 30, display: 'flex', gap: 16}}>{[0, 1, 2].map((i) => <div key={i} style={{flex: 1, height: 120, borderRadius: 24, background: '#E6ECFA'}} />)}</div>
          </div>
        </PhoneUI>
        <svg width={1080} height={1920} style={{position: 'absolute'}}>
          <g transform={`translate(230,330) scale(${sp(g, a + 4) * 0.8 * (g < T.inside - 4 ? 1 : 0)})`}>
            <path d="M0,-110 L90,-74 L90,10 Q90,90 0,130 Q-90,90 -90,10 L-90,-74Z" fill={C.grn} stroke={OUT} strokeWidth={10} />
            <path d="M-40,8 L-10,38 L46,-24" stroke="#fff" strokeWidth={18} fill="none" strokeLinecap="round" strokeLinejoin="round" />
          </g>
          <Joe g={g} x={235} y={1262} s={1.0} expr={g > T.inside ? 'happy' : 'n'} look={1} aR={g > T.inside ? [60, 110] : [14, 12]} seed={3} />
        </svg>
      </Cam>
      <CTA g={g} at={T.inside} />
    </AbsoluteFill>
  );
};

/* ============ captions ============ */
type W = {w: string; s: number; e: number};
const WS = words as W[];
const GROUPS: number[][] = (() => {
  const out: number[][] = []; let cur: number[] = [];
  WS.forEach((w, i) => { cur.push(i); if (/[.,?!]$/.test(w.w) || cur.length >= 3) { out.push(cur); cur = []; } });
  if (cur.length) out.push(cur);
  return out;
})();
const HIDE = [[S(11.2), S(14.1)]];
const RED = new Set(["DON'T", 'CANCELED', 'CARD', 'WORST', 'NEVER', 'SCAMMERS']);
const GRN = new Set(['FREE', 'APP', 'ONLY']);
const Captions: React.FC<{g: number}> = ({g}) => {
  if (HIDE.some(([a, b]) => g >= a && g < b)) return null;
  const gi = GROUPS.findIndex((grp, k) => {
    const st = WS[grp[0]].s * FPS - 2;
    const nx = k + 1 < GROUPS.length ? WS[GROUPS[k + 1][0]].s * FPS - 2 : 99999;
    return g >= st && g < Math.min(nx, WS[grp[grp.length - 1]].e * FPS + 22);
  });
  if (gi < 0) return null;
  const grp = GROUPS[gi];
  const txt = grp.map((i) => WS[i].w.replace(/[.,?!]+$/g, '').toUpperCase());
  const fs = Math.min(84, 800 / (txt.join(' ').length * 0.74));
  return (
    <div style={{position: 'absolute', left: 70, width: 860, top: 1290, height: 150, display: 'flex', alignItems: 'center', justifyContent: 'center', gap: 34}}>
      {grp.map((i, k) => {
        const w = WS[i], t = txt[k], st = w.s * FPS - 1;
        if (g < st) return <span key={i} style={{fontFamily: "'Archivo Black'", fontSize: fs, opacity: 0}}>{t}</span>;
        const p = spring({frame: g - st, fps: FPS, config: {damping: 11, stiffness: 240, mass: 0.5}});
        const active = g < w.e * FPS + 3;
        let col = active ? C.yel : '#F5F7FF';
        if (RED.has(t)) col = '#FF4D42';
        if (GRN.has(t)) col = '#3BE07A';
        return <span key={i} style={{fontFamily: "'Archivo Black'", fontSize: fs, color: col, display: 'inline-block', transform: `scale(${(0.6 + 0.4 * p) * (active ? 1.08 : 1)}) translateY(${(1 - p) * 20}px)`, WebkitTextStroke: '12px #000', paintOrder: 'stroke fill', textShadow: '0 8px 0 rgba(0,0,0,.6), 0 0 30px rgba(0,0,0,.6)'}}>{t}</span>;
      })}
    </div>
  );
};

const FLASH: [number, string][] = [[0, '255,59,48'], [T.dont, '255,59,48'], [T.tap + 4, '255,255,255'], [T.card, '255,59,48'], [T.worst, '255,255,255'], [T.worst + 12, '255,59,48'], [T.never + 10, '255,59,48'], [T.topres + 6, '255,214,10'], [T.free, '34,197,94'], [T.flights2, '255,59,48']];
const Flash: React.FC<{g: number}> = ({g}) => {
  let o = 0, c = '255,255,255';
  for (const [f, col] of FLASH) if (g >= f && g < f + 8) { const v = 0.5 * Math.exp(-(g - f) / 2.2); if (v > o) { o = v; c = col; } }
  return o > 0.01 ? <AbsoluteFill style={{background: `rgba(${c},${o})`, mixBlendMode: 'screen'}} /> : null;
};
const HUD: React.FC<{g: number}> = ({g}) => (
  <>
    <div style={{position: 'absolute', left: 0, top: 0, height: 10, width: (1080 * g) / (DUR2 - 1), background: C.yel, boxShadow: '0 0 14px rgba(255,214,10,.7)'}} />
    <div style={{position: 'absolute', left: 56, top: 116, display: 'flex', alignItems: 'center', gap: 12}}>
      <div style={{padding: '6px 18px 4px', borderRadius: 14, background: C.red, fontFamily: F.t, fontSize: 36, color: '#fff', letterSpacing: 1, border: '4px solid #0B1022', boxShadow: '0 6px 0 #0B1022'}}>SCAM FILES</div>
      <div style={{padding: '6px 14px 4px', borderRadius: 14, background: '#0B1022', fontFamily: F.t, fontSize: 30, color: C.yel}}>#002</div>
    </div>
  </>
);

export const Ep2b: React.FC = () => {
  const g = useCurrentFrame();
  const on = (a: number, b: number) => g >= a && g < b;
  const K = 12;
  return (
    <AbsoluteFill style={{background: '#13234A', overflow: 'hidden'}}>
      <Defs />
      {on(0, T.whatever + 4) && <Wrap g={g} a={-20} b={T.whatever + 4} outT="whip"><Hook g={g} t={g + K} /></Wrap>}
      {on(T.whatever - 5, T.line + 4) && <Wrap g={g} a={T.whatever - 5} b={T.line + 4} inT="whip" outT="zoom"><Search g={g} /></Wrap>}
      {on(T.line - 5, T.search + 4) && <Wrap g={g} a={T.line - 5} b={T.search + 4} inT="zoom" outT="whip"><Gate g={g} /></Wrap>}
      {on(T.search - 5, T.thank - 2) && <Wrap g={g} a={T.search - 5} b={T.thank - 2} inT="whip" outT="down"><Dial g={g} /></Wrap>}
      {on(T.thank - 11, T.fee + 4) && <Wrap g={g} a={T.thank - 11} b={T.fee + 4} inT="up" outT="zoom"><Call g={g} /></Wrap>}
      {on(T.fee - 5, T.worst + 2) && <Wrap g={g} a={T.fee - 5} b={T.worst + 2} inT="zoom"><Fee g={g} /></Wrap>}
      {on(T.worst, T.thatnum + 4) && <Wrap g={g} a={T.worst} b={T.thatnum + 4} inT="glitch" outT="fade"><Reveal g={g} /></Wrap>}
      {on(T.thatnum - 5, T.scammers + 4) && <Wrap g={g} a={T.thatnum - 5} b={T.scammers + 4} inT="fade" outT="whip"><Never g={g} /></Wrap>}
      {on(T.scammers - 5, T.wait + 4) && <Wrap g={g} a={T.scammers - 5} b={T.wait + 4} inT="whip" outT="zoom"><Rank g={g} /></Wrap>}
      {on(T.wait - 5, T.real + 4) && <Wrap g={g} a={T.wait - 5} b={T.real + 4} inT="zoom" outT="whipR"><Wait g={g} /></Wrap>}
      {on(T.real - 5, T.only + 4) && <Wrap g={g} a={T.real - 5} b={T.only + 4} inT="whipL" outT="down"><Free g={g} /></Wrap>}
      {on(T.only - 5, T.because + 4) && <Wrap g={g} a={T.only - 5} b={T.because + 4} inT="up" outT="zoom"><App g={g} /></Wrap>}
      {on(T.because - 5, DUR2) && <Wrap g={g} a={T.because - 5} b={DUR2 + 30} inT="iris"><Hook g={g} t={g - DUR2 + K} pre /></Wrap>}
      <AbsoluteFill style={{background: 'radial-gradient(ellipse at 50% 45%, transparent 60%, rgba(5,8,20,.45) 100%)', pointerEvents: 'none'}} />
      <Flash g={g} />
      <Captions g={g} />
      <HUD g={g} />
    </AbsoluteFill>
  );
};
```

## FILE: stills.mjs
```mjs
import {bundle} from '@remotion/bundler';
import {selectComposition, renderStill} from '@remotion/renderer';
import path from 'path';
const frames = process.argv.slice(2).map(Number);
const serveUrl = await bundle({entryPoint: path.resolve('src/index.ts')});
const comp = await selectComposition({serveUrl, id: process.env.COMP || 'SF001'});
for (const f of frames) {
  await renderStill({composition: comp, serveUrl, output: `out/s_${String(f).padStart(4,'0')}.png`, frame: f, scale: 0.4});
}
console.log('ok');
```

## FILE: tx.py
```py
import soundfile as sf, json
from faster_whisper import WhisperModel
a,sr=sf.read('/home/claude/sf002/in/v16.wav',dtype='float32')
m=WhisperModel('small.en',device='cpu',compute_type='int8')
segs,_=m.transcribe(a,word_timestamps=True,language='en')
w=[]
for s in segs:
  for x in s.words: w.append({'w':x.word.strip(),'s':round(x.start,2),'e':round(x.end,2)})
json.dump(w,open('/home/claude/sf002/words.json','w'))
print(' '.join(f"{x['w']}@{x['s']}" for x in w))
```

## FILE: audio/music.py
```py
import numpy as np, soundfile as sf, tinysoundfont as tsf
from scipy.signal import butter, sosfilt
SR=48000; DUR=39.47; N=int(SR*DUR)
SF='/home/claude/sf002/gu.sf2'
def render(events, progs):
    s=tsf.Synth(samplerate=SR, gain=-3); sfid=s.sfload(SF)
    for ch,(pr,drum) in progs.items():
        (s.program_select(ch, sfid, 128, 0, True) if drum else s.program_select(ch, sfid, 0, pr))
    ev=[]
    for (t,ch,k,v,d) in events:
        ev.append((t,1,ch,k,v)); ev.append((t+d,0,ch,k,0))
    ev.sort(key=lambda e:(e[0],e[1]))
    out=np.zeros((N+SR,2),np.float32); pos=0
    for (t,on,ch,k,v) in ev:
        tgt=min(int(t*SR),N)
        if tgt>pos:
            b=np.frombuffer(s.generate(tgt-pos),dtype=np.float32).reshape(-1,2); out[pos:pos+len(b)]=b; pos=tgt
        if on: s.noteon(ch,k,v)
        else: s.noteoff(ch,k)
    b=np.frombuffer(s.generate(N+SR-pos),dtype=np.float32).reshape(-1,2); out[pos:pos+len(b)]=b
    return out[:N]

B=60/84; BAR=4*B
E=[]
def n(t,ch,k,v,d): E.append((t,ch,k,v,d))
mn=[[38,50,53,57],[34,46,50,53],[41,45,48,53],[36,48,52,55]]
mj=[[38,50,54,57],[33,49,52,57],[35,47,50,54],[31,47,50,55]]
def sec(t0,t1,mode):
    t=t0;i=0
    while t<t1-0.05:
        ch=(mj if mode=='safe' else mn)[i%4]; bl=min(BAR,t1-t)
        for k in ch[1:]: n(t,1,k,40 if mode!='safe' else 36,bl)          # warm pad
        n(t,2,ch[0],50 if mode!='tense' else 58,bl)                        # low strings root
        if mode in('tense','main','safe'):
            for j,st in enumerate([0,1.5,3]):
                if st*B<bl: n(t+st*B,3,ch[1+(j+i)%3]+12,34 if mode!='safe' else 40,B*1.4)   # sparse piano
        if mode in('main','tense'):
            for j in range(8):
                if j*B/2<bl: n(t+j*B/2,9,37,22 if j%2 else 30,0.05)            # soft clock tick
        if mode=='tense':
            n(t,9,36,46,0.2); n(t+B*0.35,9,36,34,0.2)                          # heartbeat
            n(t+2*B,9,36,46,0.2); n(t+2*B+B*0.35,9,36,34,0.2)
        t+=BAR;i+=1
n(0.0,2,26,70,2.4); n(0.0,9,52,40,2.0)   # low swell + soft cymbal
sec(0.0,11.2,'main'); sec(11.2,18.3,'calm'); sec(18.3,21.4,'tense')
n(21.48,2,26,72,1.6); n(21.48,9,36,60,0.3)
sec(23.1,32.95,'tense'); sec(32.95,36.1,'safe'); sec(36.1,39.47,'main')
progs={1:(89,0),2:(49,0),3:(0,0),9:(0,1)}
m=render(E,progs); m=m/np.max(np.abs(m))*0.9
sf.write('/home/claude/sf002/aud/music2.wav',m,SR); print('ok')
```

## FILE: audio/fxdefs.py
```py
rng=np.random.default_rng(7)
t_=lambda d:np.arange(int(SR*d))/SR
def bp(x,lo,hi,o=2): return sosfilt(butter(o,[lo,hi],'bandpass',fs=SR,output='sos'),x)
def lp(x,f): return sosfilt(butter(2,f,'lowpass',fs=SR,output='sos'),x)
def hp(x,f): return sosfilt(butter(2,f,'highpass',fs=SR,output='sos'),x)
def env(n,a=0.005,r=0.2):
  t=np.arange(n)/SR; return np.minimum(1,t/a)*np.exp(-t/r)
def ding(f1=1318,f2=1760):
  t=t_(0.6); x=np.sin(2*np.pi*f1*t)*env(len(t),0.003,0.12)+0.7*np.sin(2*np.pi*f2*t)*np.where(t>0.09,env(len(t),0.003,0.15)[:len(t)]*0+np.exp(-(t-0.09).clip(0)/0.15)*(t>0.09),0)
  return x*0.5
def whoosh(d=0.45,up=True):
  n=int(SR*d); x=rng.standard_normal(n); out=np.zeros(n)
  for i,s in enumerate(range(0,n,2400)):
    k=s/n; fc=(400+2600*k) if up else (3000-2600*k)
    seg=bp(x[s:s+2400],fc*0.6,fc*1.4); out[s:s+len(seg)]=seg
  w=np.sin(np.pi*np.linspace(0,1,n))**2; return out*w*0.9
def boom():
  t=t_(1.0); f=55+80*np.exp(-t/0.05); ph=2*np.cumsum(f)/SR*np.pi
  x=np.sin(ph)*np.exp(-t/0.35)+0.4*lp(rng.standard_normal(len(t)),900)*np.exp(-t/0.06)
  return x*0.9
def thud():
  t=t_(0.4); f=90+60*np.exp(-t/0.03); return (np.sin(2*np.pi*np.cumsum(f)/SR)*np.exp(-t/0.12)+0.3*lp(rng.standard_normal(len(t)),1500)*np.exp(-t/0.03))*0.8
def click():
  t=t_(0.05); return hp(rng.standard_normal(len(t)),2000)*np.exp(-t/0.006)*0.6
def pop():
  t=t_(0.12); f=500+700*np.exp(-t/0.02); return np.sin(2*np.pi*np.cumsum(f)/SR)*np.exp(-t/0.04)*0.6
def coin(f=2600):
  t=t_(0.25); return (np.sin(2*np.pi*f*t)+0.5*np.sin(2*np.pi*f*2.7*t))*np.exp(-t/0.06)*0.35
def glitch(d=0.5):
  n=int(SR*d); x=np.zeros(n)
  for s in range(0,n,1800):
    if rng.random()<0.6: x[s:s+1800]=np.sign(np.sin(2*np.pi*rng.uniform(80,900)*np.arange(min(1800,n-s))/SR))*rng.uniform(.2,.6)
  return hp(x,300)*0.5
def beat():
  t=t_(0.35); return np.sin(2*np.pi*48*t)*np.exp(-t/0.09)*1.0
def chime(base=880):
  t=t_(0.8); return sum(np.sin(2*np.pi*base*m*t)*np.exp(-t/0.25)/(i+1) for i,m in enumerate([1,1.5,2]))*0.4
def riser(d=0.8):
  n=int(SR*d); t=np.arange(n)/SR; f=200+1400*(t/d)**2
  return (0.5*bp(rng.standard_normal(n),300,5000)+0.5*np.sin(2*np.pi*np.cumsum(f)/SR))*(t/d)**2*0.6
def buzz(d=0.6):
  t=t_(d); am=(np.sin(2*np.pi*12*t)>0).astype(float); return np.sign(np.sin(2*np.pi*170*t))*am*0.25*lp(np.ones(len(t)),50)
def dust(d=1.0):
  n=int(SR*d); return hp(rng.standard_normal(n),3000)*np.sin(np.pi*np.linspace(0,1,n))*0.25
```

## FILE: audio/mix.py
```py
import numpy as np, soundfile as sf
from scipy.signal import butter, sosfilt
SR=48000; N=int(SR*39.47)
exec(open('fxdefs.py').read())
v,vsr=sf.read('/home/claude/sf002/in/voice_fast.wav',dtype='float32')
if v.ndim>1: v=v.mean(1)
if vsr!=SR:  # Gemini TTS = 24 kHz: without this the voice plays 2x fast (unintelligible)
  from scipy.signal import resample_poly; from math import gcd; k=gcd(SR,vsr); v=resample_poly(v,SR//k,vsr//k).astype('float32')
v=np.pad(v/np.max(np.abs(v))*0.9,(0,N))[:N]
m,_=sf.read('music2.wav'); m=m.mean(1)[:N]; m=np.pad(m,(0,N-len(m)))
gm,_=sf.read('gmfx.wav'); gm=gm.mean(1)[:N]; gm=np.pad(gm,(0,N-len(gm)))
gm=gm/ (np.max(np.abs(gm))+1e-9)
fx=np.zeros(N)
def add(at,x,g):
  s=int(at*SR); e=min(N,s+len(x))
  if s<N: fx[s:e]+=x[:e-s]*g
def flaps(t0,n,step=0.045,g=0.09):
  for i in range(n): add(t0+i*step+rng.uniform(0,0.01),click(),g*rng.uniform(.6,1))
flaps(0.0,22); add(0.0,boom(),0.16)
add(2.5,whoosh(0.4),0.12)
for a in np.arange(2.75,3.6,0.07): add(a,click(),0.06)
add(3.76,thud(),0.17)
add(6.6,whoosh(0.4),0.12); add(8.2,whoosh(0.35),0.1)
add(9.69,click(),0.15); add(9.72,pop(),0.12)
add(11.0,whoosh(0.4,False),0.1)
for a in [14.24,14.82,15.72]: add(a,pop(),0.13); 
add(16.5,glitch(0.12),0.06); add(17.65,glitch(0.08),0.05)
add(18.2,whoosh(0.35),0.1)
for a in np.arange(19.5,20.1,0.075): add(a,click(),0.06)
add(20.12,beat(),0.18); add(20.6,beat(),0.16)
add(21.48,glitch(0.4),0.1); add(21.85,whoosh(0.3),0.1)
add(23.0,whoosh(0.3,False),0.08); add(24.25,whoosh(0.45),0.1); add(24.55,thud(),0.13)
add(26.1,whoosh(0.3),0.1)
for a in [26.6,26.75,26.9,27.05,27.2]: add(a,coin(2200+rng.uniform(0,900)),0.09)
add(27.05,chime(1320),0.07)
add(27.6,whoosh(0.35),0.1); flaps(28.35,24,0.05,0.07)
add(29.5,whoosh(0.35),0.1); add(31.72,chime(1046),0.12); add(31.72,thud(),0.1)
add(32.9,whoosh(0.4),0.1); add(35.3,click(),0.12); add(35.35,chime(880),0.11)
add(36.05,whoosh(0.4),0.1); flaps(37.85,22,0.045,0.08)
fx*=0.8
fx+= gm*0.1
t=np.arange(N)/SR
ve=np.sqrt(np.convolve(v**2,np.ones(2400)/2400,'same')); act=np.convolve((ve>0.03).astype(float),np.ones(9600)/9600,'same')
m=m/np.max(np.abs(m))*0.12*(1-0.4*act)
mix=v+fx+m
fade=np.ones(N); fade[-int(0.03*SR):]=np.linspace(1,0.6,int(0.03*SR))
mix*=fade
sf.write('mix2.wav',np.stack([mix,mix],1).astype(np.float32),SR,subtype='FLOAT')
def rms(x): return 20*np.log10(np.sqrt(np.mean(x**2))+1e-9)
print('voice',round(rms(v),1),'music',round(rms(m),1),'fx',round(rms(fx),1),'peak',round(float(np.max(np.abs(mix))),2))
```
