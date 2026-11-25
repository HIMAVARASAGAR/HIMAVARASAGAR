```aura width=1000 height=360
<div style={{ display: 'flex', width: 1000, height: 360, background: '#0d1117', color: '#e6edf3', fontFamily: 'Inter', position: 'relative', overflow: 'hidden', borderRadius: 12, border: '1px solid #21262d' }}>
  {/* Full-canvas living SVG backdrop & signal field */}
  <svg width="1000" height="360" viewBox="0 0 1000 360" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="glowBlue" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="#388bfd" stopOpacity="0.22" />
        <stop offset="60%" stopColor="#388bfd" stopOpacity="0.05" />
        <stop offset="100%" stopColor="#0d1117" stopOpacity="0" />
      </radialGradient>
      <radialGradient id="glowPurple" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="#a371f7" stopOpacity="0.18" />
        <stop offset="60%" stopColor="#a371f7" stopOpacity="0.04" />
        <stop offset="100%" stopColor="#0d1117" stopOpacity="0" />
      </radialGradient>
      <radialGradient id="glowGreen" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="#3fb950" stopOpacity="0.14" />
        <stop offset="100%" stopColor="#0d1117" stopOpacity="0" />
      </radialGradient>
      <linearGradient id="waveFade" x1="0%" y1="0%" x2="100%" y2="0%">
        <stop offset="0%" stopColor="#ffffff" stopOpacity="0" />
        <stop offset="15%" stopColor="#ffffff" stopOpacity="1" />
        <stop offset="85%" stopColor="#ffffff" stopOpacity="1" />
        <stop offset="100%" stopColor="#ffffff" stopOpacity="0" />
      </linearGradient>
      <linearGradient id="scanBeam" x1="0%" y1="0%" x2="100%" y2="0%">
        <stop offset="0%" stopColor="#58a6ff" stopOpacity="0" />
        <stop offset="50%" stopColor="#58a6ff" stopOpacity="0.10" />
        <stop offset="100%" stopColor="#58a6ff" stopOpacity="0" />
      </linearGradient>
      <linearGradient id="primaryWaveGrad" x1="0%" y1="0%" x2="100%" y2="0%">
        <stop offset="0%" stopColor="#58a6ff" />
        <stop offset="50%" stopColor="#79c0ff" />
        <stop offset="100%" stopColor="#a371f7" />
      </linearGradient>
      <filter id="softGlow" x="-20%" y="-20%" width="140%" height="140%">
        <feGaussianBlur stdDeviation="3.5" result="blur" />
        <feMerge>
          <feMergeNode in="blur" />
          <feMergeNode in="SourceGraphic" />
        </feMerge>
      </filter>
      <mask id="fieldMask">
        <rect x="440" y="20" width="540" height="320" fill="url(#waveFade)" />
      </mask>
      <clipPath id="waveClip">
        <rect x="440" y="20" width="540" height="320" />
      </clipPath>
    </defs>

    {/* Drifting Ambient Orbs */}
    <circle cx="740" cy="110" r="240" fill="url(#glowBlue)">
      <animateTransform attributeName="transform" type="translate" values="0,0; -35,25; 20,-15; 0,0" dur="14s" repeatCount="indefinite" />
    </circle>
    <circle cx="820" cy="260" r="220" fill="url(#glowPurple)">
      <animateTransform attributeName="transform" type="translate" values="0,0; 30,-25; -20,15; 0,0" dur="18s" repeatCount="indefinite" />
    </circle>
    <circle cx="600" cy="220" r="160" fill="url(#glowGreen)">
      <animateTransform attributeName="transform" type="translate" values="0,0; 25,20; -15,-20; 0,0" dur="11s" repeatCount="indefinite" />
    </circle>

    {/* Subtle Technical Grid & Reticle on Right Field */}
    <g mask="url(#fieldMask)" opacity="0.35">
      <line x1="440" y1="90" x2="980" y2="90" stroke="#30363d" strokeWidth="0.75" strokeDasharray="3 5" />
      <line x1="440" y1="180" x2="980" y2="180" stroke="#30363d" strokeWidth="1" />
      <line x1="440" y1="270" x2="980" y2="270" stroke="#30363d" strokeWidth="0.75" strokeDasharray="3 5" />
      <line x1="540" y1="30" x2="540" y2="330" stroke="#30363d" strokeWidth="0.75" strokeDasharray="3 5" />
      <line x1="710" y1="30" x2="710" y2="330" stroke="#30363d" strokeWidth="0.75" strokeDasharray="3 5" />
      <line x1="880" y1="30" x2="880" y2="330" stroke="#30363d" strokeWidth="0.75" strokeDasharray="3 5" />
    </g>

    {/* Rotating Phase Rings */}
    <g mask="url(#fieldMask)">
      <circle cx="710" cy="180" r="108" fill="none" stroke="#30363d" strokeWidth="1" strokeDasharray="6 10" opacity="0.65">
        <animateTransform attributeName="transform" type="rotate" from="0 710 180" to="360 710 180" dur="28s" repeatCount="indefinite" />
      </circle>
      <circle cx="710" cy="180" r="76" fill="none" stroke="#58a6ff" strokeWidth="1" strokeDasharray="18 24 4 14" opacity="0.35">
        <animateTransform attributeName="transform" type="rotate" from="360 710 180" to="0 710 180" dur="18s" repeatCount="indefinite" />
      </circle>
      <circle cx="710" cy="180" r="42" fill="none" stroke="#a371f7" strokeWidth="0.8" strokeDasharray="3 7" opacity="0.35">
        <animateTransform attributeName="transform" type="rotate" from="0 710 180" to="360 710 180" dur="12s" repeatCount="indefinite" />
      </circle>
    </g>

    {/* Live Oscilloscope Spectrum Bars */}
    <g mask="url(#fieldMask)" opacity="0.45">
      {Array.from({ length: 24 }).map((_, i) => {
        const x = 472 + i * 20;
        const baseH = 12 + ((i * 19) % 28);
        const peakH = baseH + 18 + ((i * 7) % 24);
        const dur = (1.8 + (i % 5) * 0.35).toFixed(2);
        const begin = ((i % 7) * 0.22).toFixed(2);
        return (
          <rect
            key={i}
            x={x}
            y={180 - baseH / 2}
            width="2"
            height={baseH}
            rx="1"
            fill={i % 3 === 0 ? '#58a6ff' : i % 3 === 1 ? '#a371f7' : '#3fb950'}
          >
            <animate attributeName="height" values={`${baseH};${peakH};${baseH}`} dur={`${dur}s`} begin={`${begin}s`} repeatCount="indefinite" />
            <animate attributeName="y" values={`${180 - baseH / 2};${180 - peakH / 2};${180 - baseH / 2}`} dur={`${dur}s`} begin={`${begin}s`} repeatCount="indefinite" />
          </rect>
        );
      })}
    </g>

    {/* Seamless Flowing Harmonic Waves */}
    <g mask="url(#fieldMask)" clipPath="url(#waveClip)">
      {/* Carrier Envelope (dashed, counter-flowing) */}
      <path
        d="M 280 180 C 320 145, 360 145, 400 180 C 440 215, 480 215, 520 180 C 560 145, 600 145, 640 180 C 680 215, 720 215, 760 180 C 800 145, 840 145, 880 180 C 920 215, 960 215, 1000 180 C 1040 145, 1080 145, 1120 180"
        fill="none"
        stroke="#3fb950"
        strokeWidth="1.2"
        strokeDasharray="4 6"
        opacity="0.55"
      >
        <animateTransform attributeName="transform" type="translate" from="-240 0" to="0 0" dur="6.5s" repeatCount="indefinite" />
      </path>

      {/* Secondary Harmonic Wave */}
      <path
        d="M 280 180 C 310 120, 340 120, 370 180 C 400 240, 430 240, 460 180 C 490 120, 520 120, 550 180 C 580 240, 610 240, 640 180 C 670 120, 700 120, 730 180 C 760 240, 790 240, 820 180 C 850 120, 880 120, 910 180 C 940 240, 970 240, 1000 180 C 1030 120, 1060 120, 1090 180 C 1120 240, 1150 240, 1180 180"
        fill="none"
        stroke="#a371f7"
        strokeWidth="1.8"
        opacity="0.72"
        filter="url(#softGlow)"
      >
        <animateTransform attributeName="transform" type="translate" from="0 0" to="-180 0" dur="4.2s" repeatCount="indefinite" />
      </path>

      {/* Primary Signal Wave */}
      <path
        d="M 280 180 C 320 96, 360 96, 400 180 C 440 264, 480 264, 520 180 C 560 96, 600 96, 640 180 C 680 264, 720 264, 760 180 C 800 96, 840 96, 880 180 C 920 264, 960 264, 1000 180 C 1040 96, 1080 96, 1120 180 C 1160 264, 1200 264, 1240 180"
        fill="none"
        stroke="url(#primaryWaveGrad)"
        strokeWidth="2.5"
        filter="url(#softGlow)"
      >
        <animateTransform attributeName="transform" type="translate" from="0 0" to="-240 0" dur="5.2s" repeatCount="indefinite" />
      </path>

      {/* Sweeping Scan Beam */}
      <rect x="420" y="30" width="70" height="300" fill="url(#scanBeam)">
        <animate attributeName="x" values="420;960;420" dur="9s" repeatCount="indefinite" />
      </rect>
    </g>

    {/* Center Node Pulse */}
    <circle cx="710" cy="180" r="3.5" fill="#79c0ff" filter="url(#softGlow)">
      <animate attributeName="r" values="2.5;4.5;2.5" dur="2.8s" repeatCount="indefinite" />
      <animate attributeName="opacity" values="0.7;1;0.7" dur="2.8s" repeatCount="indefinite" />
    </circle>
    <circle cx="710" cy="180" r="10" fill="none" stroke="#58a6ff" strokeWidth="1" opacity="0.5">
      <animate attributeName="r" values="4;22" dur="2.8s" repeatCount="indefinite" />
      <animate attributeName="opacity" values="0.6;0" dur="2.8s" repeatCount="indefinite" />
    </circle>

    {/* Top-left live indicator dot */}
    <circle cx="52" cy="51" r="3.5" fill="#3fb950">
      <animate attributeName="opacity" values="1;0.35;1" dur="2.4s" repeatCount="indefinite" />
    </circle>
  </svg>

  {/* Left Editorial Content Column */}
  <div style={{ display: 'flex', flexDirection: 'column', width: 490, height: '100%', padding: '44px 48px', justifyContent: 'space-between' }}>
    
    {/* Identity Header */}
    <div style={{ display: 'flex', flexDirection: 'column' }}>
      <div style={{ display: 'flex', alignItems: 'center', marginBottom: 14, paddingLeft: 16 }}>
        <div style={{ display: 'flex', fontSize: 11, color: '#8b949e', fontWeight: 600, letterSpacing: '2px' }}>
          ELECTRONICS & COMMUNICATION
        </div>
      </div>

      <div style={{ display: 'flex', fontSize: 44, fontWeight: 800, letterSpacing: '-1.5px', color: '#ffffff', lineHeight: 1.05 }}>
        HIMA VARA SAGAR
      </div>
    </div>

    {/* Languages & Live GitHub Metrics */}
    <div style={{ display: 'flex', flexDirection: 'column', gap: 24 }}>
      {/* Dynamic Languages Bar */}
      <div style={{ display: 'flex', flexDirection: 'column', width: '100%', gap: 12 }}>
        <div style={{ display: 'flex', width: '100%', height: 6, borderRadius: 3, background: '#21262d', overflow: 'hidden' }}>
          {(() => {
            const langs = github?.languages && github.languages.length > 0 ? github.languages.slice(0, 5) : [{ percentage: 60, color: '#3178c6' }, { percentage: 40, color: '#f1e05a' }];
            return langs.map((l, i) => (
              <div key={i} style={{ display: 'flex', width: `${l.percentage}%`, height: '100%', background: l.color || '#8b949e' }} />
            ));
          })()}
        </div>
        <div style={{ display: 'flex', flexWrap: 'wrap', gap: 16 }}>
          {(() => {
            const langs = github?.languages && github.languages.length > 0 ? github.languages.slice(0, 5) : [{ name: 'TypeScript', percentage: 60, color: '#3178c6' }, { name: 'JavaScript', percentage: 40, color: '#f1e05a' }];
            return langs.map((l, i) => (
              <div key={i} style={{ display: 'flex', alignItems: 'center', gap: 6 }}>
                <div style={{ display: 'flex', width: 7, height: 7, borderRadius: 4, background: l.color || '#8b949e' }} />
                <div style={{ display: 'flex', fontSize: 11, color: '#8b949e', fontWeight: 600 }}>
                  {l.name}
                </div>
              </div>
            ));
          })()}
        </div>
      </div>

      {/* Metrics Row */}
      <div style={{ display: 'flex', gap: 44, paddingTop: 18, borderTop: '1px solid #21262d' }}>
        <div style={{ display: 'flex', flexDirection: 'column' }}>
          <div style={{ display: 'flex', fontSize: 10, color: '#8b949e', fontWeight: 700, letterSpacing: '1.5px' }}>COMMITS</div>
          <div style={{ display: 'flex', fontSize: 26, color: '#f0f6fc', fontWeight: 700, marginTop: 4 }}>{github?.stats?.totalCommits || 0}</div>
        </div>
        <div style={{ display: 'flex', flexDirection: 'column' }}>
          <div style={{ display: 'flex', fontSize: 10, color: '#8b949e', fontWeight: 700, letterSpacing: '1.5px' }}>REPOSITORIES</div>
          <div style={{ display: 'flex', fontSize: 26, color: '#f0f6fc', fontWeight: 700, marginTop: 4 }}>{github?.stats?.totalRepos || 0}</div>
        </div>
        <div style={{ display: 'flex', flexDirection: 'column' }}>
          <div style={{ display: 'flex', fontSize: 10, color: '#8b949e', fontWeight: 700, letterSpacing: '1.5px' }}>STARGAZERS</div>
          <div style={{ display: 'flex', fontSize: 26, color: '#f0f6fc', fontWeight: 700, marginTop: 4 }}>{github?.stats?.totalStars || 0}</div>
        </div>
      </div>
    </div>
  </div>
</div>
```
