```aura width=860 height=204 link="https://seavik-gamma.vercel.app/"
<div style={{
  width: '100%', height: '100%', background: '#09090e',
  display: 'flex', alignItems: 'center', fontFamily: 'Inter',
  position: 'relative', overflow: 'hidden', borderRadius: 18
}}>
  <style>{`
    @keyframes float-slow {
      0%, 100% { transform: translate(0px, 0px); opacity: 0.72; }
      50% { transform: translate(260px, -18px); opacity: 1.0; }
    }
    @keyframes float-medium {
      0%, 100% { transform: translate(0px, 0px); opacity: 0.64; }
      50% { transform: translate(-210px, 16px); opacity: 0.96; }
    }
    @keyframes float-fast {
      0%, 100% { transform: translate(0px, 0px); opacity: 0.78; }
      50% { transform: translate(160px, -12px); opacity: 0.52; }
    }
    @keyframes float-pulse {
      0%, 100% { transform: scale(1); opacity: 0.72; }
      50% { transform: scale(1.18); opacity: 0.42; }
    }
    @keyframes badge-dot-pulse {
      0%, 100% { opacity: 1; }
      50% { opacity: 0.35; }
    }
    #glow-1 { animation: float-slow 10s ease-in-out infinite; }
    #glow-2 { animation: float-medium 13s ease-in-out infinite; }
    #glow-3 { animation: float-fast 11s ease-in-out infinite; }
    #glow-4 { animation: float-slow 14s ease-in-out infinite reverse; }
    #glow-5 { animation: float-pulse 9s ease-in-out infinite; }
    #status-dot { animation: badge-dot-pulse 2.2s ease-in-out infinite; }
  `}</style>

  <svg width="860" height="204" viewBox="0 0 860 204" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <radialGradient id="g1" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(110,20,210,0.72)" />
        <stop offset="45%" stopColor="rgba(90,15,180,0.32)" />
        <stop offset="75%" stopColor="rgba(90,15,180,0)" />
      </radialGradient>
      <radialGradient id="g2" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(40,80,255,0.58)" />
        <stop offset="45%" stopColor="rgba(30,60,200,0.22)" />
        <stop offset="75%" stopColor="rgba(30,60,200,0)" />
      </radialGradient>
      <radialGradient id="g3" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(0,160,255,0.44)" />
        <stop offset="75%" stopColor="rgba(0,120,220,0)" />
      </radialGradient>
      <radialGradient id="g4" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(16,185,129,0.36)" />
        <stop offset="75%" stopColor="rgba(16,185,129,0)" />
      </radialGradient>
      <radialGradient id="g5" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(160,40,255,0.48)" />
        <stop offset="75%" stopColor="rgba(130,20,220,0)" />
      </radialGradient>
      <linearGradient id="hero-beam" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0%" stopColor="#38bdf8" />
        <stop offset="50%" stopColor="#a78bfa" />
        <stop offset="100%" stopColor="#34d399" />
      </linearGradient>
    </defs>

    <ellipse id="glow-1" cx="180" cy="212" rx="250" ry="180" fill="url(#g1)" />
    <ellipse id="glow-2" cx="460" cy="222" rx="230" ry="165" fill="url(#g2)" />
    <ellipse id="glow-3" cx="680" cy="212" rx="200" ry="150" fill="url(#g3)" />
    <ellipse id="glow-4" cx="760" cy="40" rx="180" ry="130" fill="url(#g4)" />
    <ellipse id="glow-5" cx="310" cy="192" rx="170" ry="130" fill="url(#g5)" />

    <rect x="1" y="1" width="858" height="202" rx="17" fill="none" stroke="rgba(148,163,184,0.2)" strokeWidth="1.2" />
    <rect x="1" y="1" width="858" height="202" rx="17" fill="none" stroke="url(#hero-beam)" strokeWidth="2" strokeDasharray="260 1860" strokeLinecap="round" opacity="0.92">
      <animate attributeName="stroke-dashoffset" from="2120" to="0" dur="9s" repeatCount="indefinite" />
    </rect>
  </svg>

  <div style={{
    position: 'absolute', left: 42, top: 50, width: 104, height: 104,
    borderRadius: 52, background: 'linear-gradient(135deg, #7c3aed, #38bdf8, #10b981)',
    display: 'flex', alignItems: 'center', justifyContent: 'center',
  }}>
    <img src="assets/profile-dark.jpg" width={96} height={96} style={{ borderRadius: 48, objectFit: 'cover' }} />
  </div>

  <div style={{ display: 'flex', flexDirection: 'column', marginLeft: 174, gap: 7 }}>
    <div style={{ display: 'flex', alignItems: 'center', gap: 12 }}>
      <span style={{ fontSize: 36, fontWeight: 800, color: '#ffffff', letterSpacing: '-1px', lineHeight: 1 }}>
        {(github && github.user && github.user.name) || 'Mao Seavik'}
      </span>
      <div style={{
        display: 'flex', alignItems: 'center', gap: 6,
        padding: '4px 11px', borderRadius: 999,
        background: 'rgba(16,185,129,0.14)', border: '1px solid rgba(16,185,129,0.38)',
      }}>
        <div style={{ width: 7, height: 7, borderRadius: 99, background: '#34d399' }} />
        <span style={{ color: '#6ee7b7', fontSize: 11, fontWeight: 600 }}>Open to ML Roles</span>
      </div>
    </div>
    <div style={{ display: 'flex', fontSize: 15, color: 'rgba(196,181,253,0.92)', fontWeight: 500, letterSpacing: '0.2px' }}>
      Software Engineer · Phnom Penh, Cambodia
    </div>
    <div style={{ display: 'flex', gap: 8, marginTop: 6, flexWrap: 'wrap' }}>
      {['PyTorch', 'TensorFlow', 'Hugging Face', 'LangChain', 'Scikit-learn', 'FastAPI'].map(function(tag) {
        return (
          <div key={tag} style={{
            display: 'flex', padding: '4px 12px', borderRadius: 20,
            background: 'rgba(99,102,241,0.16)', border: '1px solid rgba(129,140,248,0.34)',
            color: 'rgba(224,231,255,0.94)', fontSize: 12, fontWeight: 600,
          }}>{tag}</div>
        );
      })}
    </div>
  </div>
</div>
```

```aura width=156 height=48 link="https://seavik-gamma.vercel.app/" inline align=center
<div style={{
  position: 'relative', display: 'flex', alignItems: 'center', justifyContent: 'center',
  width: '100%', height: '100%', fontFamily: 'Inter'
}}>
  <style>{`
    @keyframes bp-glow { 0%, 100% { transform: translateX(-18px); opacity: 0.45; } 50% { transform: translateX(18px); opacity: 0.85; } }
    #bp-orb { animation: bp-glow 4.5s ease-in-out infinite; }
  `}</style>
  <svg width="156" height="48" viewBox="0 0 156 48" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <linearGradient id="bp-bg" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0%" stopColor="#161824" />
        <stop offset="100%" stopColor="#0d0e16" />
      </linearGradient>
      <radialGradient id="bp-rad" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(56,189,248,0.34)" />
        <stop offset="100%" stopColor="rgba(56,189,248,0)" />
      </radialGradient>
      <linearGradient id="bp-stroke" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0%" stopColor="#38bdf8" />
        <stop offset="50%" stopColor="#a78bfa" />
        <stop offset="100%" stopColor="#e0f2fe" />
      </linearGradient>
      <clipPath id="bp-clip">
        <rect x="6" y="4" width="144" height="40" rx="20" />
      </clipPath>
    </defs>
    <rect x="6" y="4" width="144" height="40" rx="20" fill="url(#bp-bg)" />
    <g clipPath="url(#bp-clip)">
      <ellipse id="bp-orb" cx="78" cy="40" rx="54" ry="22" fill="url(#bp-rad)" />
    </g>
    <rect x="6" y="4" width="144" height="40" rx="20" fill="none" stroke="rgba(148,163,184,0.22)" strokeWidth="1" />
    <rect x="6" y="4" width="144" height="40" rx="20" fill="none" stroke="url(#bp-stroke)" strokeWidth="1.9" strokeDasharray="88 262" strokeLinecap="round">
      <animate attributeName="stroke-dashoffset" from="350" to="0" dur="3.6s" repeatCount="indefinite" />
    </rect>
  </svg>
  <div style={{ display: 'flex', alignItems: 'center', justifyContent: 'center', gap: 8 }}>
    <img src="assets/icons/portfolio.svg" width={17} height={17} />
    <span style={{ fontSize: 13.5, fontWeight: 700, color: '#f8fafc', letterSpacing: '-0.2px' }}>Portfolio</span>
  </div>
</div>
```

```aura width=182 height=48 link="https://huggingface.co/Maoseavik" inline align=center
<div style={{
  position: 'relative', display: 'flex', alignItems: 'center', justifyContent: 'center',
  width: '100%', height: '100%', fontFamily: 'Inter'
}}>
  <style>{`
    @keyframes bh-glow { 0%, 100% { transform: translateX(18px); opacity: 0.45; } 50% { transform: translateX(-18px); opacity: 0.85; } }
    #bh-orb { animation: bh-glow 4.8s ease-in-out infinite; }
  `}</style>
  <svg width="182" height="48" viewBox="0 0 182 48" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <linearGradient id="bh-bg" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0%" stopColor="#1d1810" />
        <stop offset="100%" stopColor="#120f09" />
      </linearGradient>
      <radialGradient id="bh-rad" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(251,191,36,0.34)" />
        <stop offset="100%" stopColor="rgba(251,191,36,0)" />
      </radialGradient>
      <linearGradient id="bh-stroke" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0%" stopColor="#fde047" />
        <stop offset="50%" stopColor="#f59e0b" />
        <stop offset="100%" stopColor="#fef3c7" />
      </linearGradient>
      <clipPath id="bh-clip">
        <rect x="6" y="4" width="170" height="40" rx="20" />
      </clipPath>
    </defs>
    <rect x="6" y="4" width="170" height="40" rx="20" fill="url(#bh-bg)" />
    <g clipPath="url(#bh-clip)">
      <ellipse id="bh-orb" cx="91" cy="40" rx="60" ry="22" fill="url(#bh-rad)" />
    </g>
    <rect x="6" y="4" width="170" height="40" rx="20" fill="none" stroke="rgba(251,191,36,0.24)" strokeWidth="1" />
    <rect x="6" y="4" width="170" height="40" rx="20" fill="none" stroke="url(#bh-stroke)" strokeWidth="1.9" strokeDasharray="96 306" strokeLinecap="round">
      <animate attributeName="stroke-dashoffset" from="402" to="0" dur="3.8s" repeatCount="indefinite" />
    </rect>
  </svg>
  <div style={{ display: 'flex', alignItems: 'center', justifyContent: 'center', gap: 8 }}>
    <img src="assets/icons/huggingface.svg" width={19} height={19} />
    <span style={{ fontSize: 13.5, fontWeight: 700, color: '#fef9c3', letterSpacing: '-0.2px' }}>Hugging Face</span>
  </div>
</div>
```

```aura width=156 height=48 link="https://www.linkedin.com/in/mao-seavik-003a0a372" inline align=center
<div style={{
  position: 'relative', display: 'flex', alignItems: 'center', justifyContent: 'center',
  width: '100%', height: '100%', fontFamily: 'Inter'
}}>
  <style>{`
    @keyframes bl-glow { 0%, 100% { transform: translateX(-16px); opacity: 0.45; } 50% { transform: translateX(16px); opacity: 0.85; } }
    #bl-orb { animation: bl-glow 5s ease-in-out infinite; }
  `}</style>
  <svg width="156" height="48" viewBox="0 0 156 48" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <linearGradient id="bl-bg" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0%" stopColor="#0f1d2e" />
        <stop offset="100%" stopColor="#08121f" />
      </linearGradient>
      <radialGradient id="bl-rad" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(14,165,233,0.36)" />
        <stop offset="100%" stopColor="rgba(14,165,233,0)" />
      </radialGradient>
      <linearGradient id="bl-stroke" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0%" stopColor="#38bdf8" />
        <stop offset="50%" stopColor="#0284c7" />
        <stop offset="100%" stopColor="#e0f2fe" />
      </linearGradient>
      <clipPath id="bl-clip">
        <rect x="6" y="4" width="144" height="40" rx="20" />
      </clipPath>
    </defs>
    <rect x="6" y="4" width="144" height="40" rx="20" fill="url(#bl-bg)" />
    <g clipPath="url(#bl-clip)">
      <ellipse id="bl-orb" cx="78" cy="40" rx="54" ry="22" fill="url(#bl-rad)" />
    </g>
    <rect x="6" y="4" width="144" height="40" rx="20" fill="none" stroke="rgba(56,189,248,0.24)" strokeWidth="1" />
    <rect x="6" y="4" width="144" height="40" rx="20" fill="none" stroke="url(#bl-stroke)" strokeWidth="1.9" strokeDasharray="88 262" strokeLinecap="round">
      <animate attributeName="stroke-dashoffset" from="175" to="-175" dur="3.6s" repeatCount="indefinite" />
    </rect>
  </svg>
  <div style={{ display: 'flex', alignItems: 'center', justifyContent: 'center', gap: 8 }}>
    <img src="assets/icons/linkedin.svg" width={17} height={17} />
    <span style={{ fontSize: 13.5, fontWeight: 700, color: '#e0f2fe', letterSpacing: '-0.2px' }}>LinkedIn</span>
  </div>
</div>
```

```aura width=152 height=48 link="https://github.com/Seavik2142" inline align=center
<div style={{
  position: 'relative', display: 'flex', alignItems: 'center', justifyContent: 'center',
  width: '100%', height: '100%', fontFamily: 'Inter'
}}>
  <style>{`
    @keyframes bg-glow { 0%, 100% { transform: translateX(16px); opacity: 0.45; } 50% { transform: translateX(-16px); opacity: 0.85; } }
    #bg-orb { animation: bg-glow 4.6s ease-in-out infinite; }
  `}</style>
  <svg width="152" height="48" viewBox="0 0 152 48" style={{ position: 'absolute', top: 0, left: 0 }}>
    <defs>
      <linearGradient id="bg-bg" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0%" stopColor="#14181b" />
        <stop offset="100%" stopColor="#0c0e11" />
      </linearGradient>
      <radialGradient id="bg-rad" cx="50%" cy="50%" r="50%">
        <stop offset="0%" stopColor="rgba(52,211,153,0.34)" />
        <stop offset="100%" stopColor="rgba(52,211,153,0)" />
      </radialGradient>
      <linearGradient id="bg-stroke" x1="0" y1="0" x2="1" y2="1">
        <stop offset="0%" stopColor="#34d399" />
        <stop offset="50%" stopColor="#38bdf8" />
        <stop offset="100%" stopColor="#ffffff" />
      </linearGradient>
      <clipPath id="bg-clip">
        <rect x="6" y="4" width="140" height="40" rx="20" />
      </clipPath>
    </defs>
    <rect x="6" y="4" width="140" height="40" rx="20" fill="url(#bg-bg)" />
    <g clipPath="url(#bg-clip)">
      <ellipse id="bg-orb" cx="76" cy="40" rx="52" ry="22" fill="url(#bg-rad)" />
    </g>
    <rect x="6" y="4" width="140" height="40" rx="20" fill="none" stroke="rgba(148,163,184,0.22)" strokeWidth="1" />
    <rect x="6" y="4" width="140" height="40" rx="20" fill="none" stroke="url(#bg-stroke)" strokeWidth="1.9" strokeDasharray="86 256" strokeLinecap="round">
      <animate attributeName="stroke-dashoffset" from="256" to="-86" dur="3.6s" repeatCount="indefinite" />
    </rect>
  </svg>
  <div style={{ display: 'flex', alignItems: 'center', justifyContent: 'center', gap: 8 }}>
    <img src="assets/icons/github.svg" width={17} height={17} />
    <span style={{ fontSize: 13.5, fontWeight: 700, color: '#f8fafc', letterSpacing: '-0.2px' }}>GitHub</span>
  </div>
</div>
```

---

### About Me

**Software Engineer** based in Phnom Penh, Cambodia, focused on building reliable full-stack web applications, scalable backend APIs, and AI-powered systems. I work across the stack with **React**, **TypeScript**, and **JavaScript** on the frontend, **Python** (**FastAPI**, **Flask**, **PyTorch**) and **PHP** (**Laravel**) on the backend, backed by **PostgreSQL** and **Oracle** databases and deployed with **Docker**, **AWS**, **Render**, and **Oracle Cloud**. Currently expanding my data engineering and analytics toolkit with **Jupyter**, **Pandas**, **NumPy**, and **Streamlit**.

- **Portfolio:** [seavik-gamma.vercel.app](https://seavik-gamma.vercel.app/)
- **Experience:** Backend Software Engineering Intern — **KRU IT Solution & ETEC Center** (`Oct 2026`)
- **Education:** B.Sc. in Computer Studies (Software Development) — **Norton University** (`2024 — Present`)
- **Award:** Team Lead, **AI Expert System & Innovation Award** (`Sep 2026`)
- **Open-Source:** Published 4 domain-adapted language models on [Hugging Face (`@Maoseavik`)](https://huggingface.co/Maoseavik)

---

### GitHub Overview

```aura width=860 height=120
(function() {
  var stats = [
    { label: 'Public Repos', value: String((github && github.stats && github.stats.totalRepos) || 27), color: '#a78bfa' },
    { label: 'Total Stars', value: String((github && github.stats && github.stats.totalStars) || 32), color: '#60a5fa' },
    { label: 'Total Commits', value: String((github && github.stats && github.stats.totalCommits) || 889), color: '#34d399' },
    { label: 'Followers', value: String((github && github.user && github.user.followers) || 7), color: '#fbbf24' },
  ];

  return (
    <div style={{
      width: '100%', height: '100%', background: '#09090e',
      display: 'flex', alignItems: 'center', justifyContent: 'center',
      fontFamily: 'Inter', borderRadius: 16,
      position: 'relative', overflow: 'hidden',
    }}>
      <style>{`
        @keyframes st-drift { 0%, 100% { transform: translateX(0px); opacity: 0.7; } 50% { transform: translateX(220px); opacity: 1; } }
        @keyframes st-drift-rev { 0%, 100% { transform: translateX(0px); opacity: 0.6; } 50% { transform: translateX(-200px); opacity: 0.95; } }
        #s-g1 { animation: st-drift 10s ease-in-out infinite; }
        #s-g2 { animation: st-drift-rev 12s ease-in-out infinite; }
      `}</style>
      <svg width="860" height="120" viewBox="0 0 860 120" style={{ position: 'absolute', top: 0, left: 0 }}>
        <defs>
          <radialGradient id="sg1" cx="50%" cy="50%" r="50%">
            <stop offset="0%" stopColor="rgba(110,20,210,0.52)" />
            <stop offset="75%" stopColor="rgba(110,20,210,0)" />
          </radialGradient>
          <radialGradient id="sg2" cx="50%" cy="50%" r="50%">
            <stop offset="0%" stopColor="rgba(16,185,129,0.38)" />
            <stop offset="75%" stopColor="rgba(16,185,129,0)" />
          </radialGradient>
          <linearGradient id="st-beam" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0%" stopColor="#a78bfa" />
            <stop offset="50%" stopColor="#38bdf8" />
            <stop offset="100%" stopColor="#34d399" />
          </linearGradient>
        </defs>
        <ellipse id="s-g1" cx="220" cy="120" rx="220" ry="120" fill="url(#sg1)" />
        <ellipse id="s-g2" cx="650" cy="115" rx="210" ry="115" fill="url(#sg2)" />
        <rect x="1" y="1" width="858" height="118" rx="15" fill="none" stroke="rgba(148,163,184,0.2)" strokeWidth="1.2" />
        <rect x="1" y="1" width="858" height="118" rx="15" fill="none" stroke="url(#st-beam)" strokeWidth="1.9" strokeDasharray="220 1730" strokeLinecap="round" opacity="0.9">
          <animate attributeName="stroke-dashoffset" from="1950" to="0" dur="10s" repeatCount="indefinite" />
        </rect>
      </svg>

      {stats.map(function(s, i) {
        return (
          <div key={s.label} style={{
            flexGrow: 1, display: 'flex', flexDirection: 'column',
            alignItems: 'center', justifyContent: 'center',
            padding: '14px 8px',
            borderRight: i < stats.length - 1 ? '1px solid rgba(255,255,255,0.07)' : 'none',
            gap: 6,
          }}>
            <div style={{ display: 'flex', fontSize: 30, fontWeight: 800, color: s.color, lineHeight: 1 }}>
              {s.value}
            </div>
            <div style={{ display: 'flex', fontSize: 11, color: 'rgba(200,195,225,0.55)', fontWeight: 600, letterSpacing: '1.4px' }}>
              {s.label.toUpperCase()}
            </div>
          </div>
        );
      })}
    </div>
  );
})()
```

---

### ML Engineering & Software Development Stack

```aura width=860 height=284
(function() {
  var categories = [
    {
      title: 'Frontend',
      color: '#38bdf8',
      items: ['JavaScript', 'HTML', 'CSS', 'React', 'TypeScript'],
    },
    {
      title: 'Backend',
      color: '#a78bfa',
      items: ['Python', 'PHP', 'PyTorch', 'FastAPI', 'Flask', 'Laravel'],
    },
    {
      title: 'Database',
      color: '#34d399',
      items: ['PostgreSQL', 'Oracle'],
    },
    {
      title: 'Ops',
      color: '#fbbf24',
      items: ['Docker', 'AWS', 'Render', 'Oracle Cloud'],
    },
    {
      title: 'Studying',
      color: '#f472b6',
      items: ['Jupyter', 'Pandas', 'NumPy', 'Streamlit'],
    },
  ];

  return (
    <div style={{
      width: '100%', height: '100%', background: '#09090e',
      display: 'flex', flexDirection: 'column', justifyContent: 'center',
      padding: '22px 30px', gap: 15, fontFamily: 'Inter',
      borderRadius: 16,
      position: 'relative', overflow: 'hidden',
    }}>
      <style>{`
        @keyframes ts-f1 { 0%, 100% { transform: translateX(0px); opacity: 0.7; } 50% { transform: translateX(260px); opacity: 1; } }
        @keyframes ts-f2 { 0%, 100% { transform: translateX(0px); opacity: 0.65; } 50% { transform: translateX(-220px); opacity: 0.95; } }
        #ts-g1 { animation: ts-f1 11s ease-in-out infinite; }
        #ts-g2 { animation: ts-f2 13s ease-in-out infinite; }
      `}</style>
      <svg width="860" height="284" viewBox="0 0 860 284" style={{ position: 'absolute', top: 0, left: 0 }}>
        <defs>
          <radialGradient id="tsg1" cx="50%" cy="50%" r="50%">
            <stop offset="0%" stopColor="rgba(115,20,215,0.52)" />
            <stop offset="75%" stopColor="rgba(115,20,215,0)" />
          </radialGradient>
          <radialGradient id="tsg2" cx="50%" cy="50%" r="50%">
            <stop offset="0%" stopColor="rgba(14,165,233,0.42)" />
            <stop offset="75%" stopColor="rgba(14,165,233,0)" />
          </radialGradient>
          <linearGradient id="ts-beam" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0%" stopColor="#38bdf8" />
            <stop offset="50%" stopColor="#a78bfa" />
            <stop offset="100%" stopColor="#34d399" />
          </linearGradient>
        </defs>
        <ellipse id="ts-g1" cx="180" cy="274" rx="260" ry="170" fill="url(#tsg1)" />
        <ellipse id="ts-g2" cx="680" cy="30" rx="220" ry="130" fill="url(#tsg2)" />
        <rect x="1" y="1" width="858" height="282" rx="15" fill="none" stroke="rgba(148,163,184,0.2)" strokeWidth="1.2" />
        <rect x="1" y="1" width="858" height="282" rx="15" fill="none" stroke="url(#ts-beam)" strokeWidth="1.9" strokeDasharray="250 2004" strokeLinecap="round" opacity="0.9">
          <animate attributeName="stroke-dashoffset" from="2254" to="0" dur="11s" repeatCount="indefinite" />
        </rect>
      </svg>

      <div style={{ display: 'flex', fontSize: 10, fontWeight: 700, color: 'rgba(180,170,220,0.55)', letterSpacing: '3px' }}>
        TECH STACK
      </div>
      <div style={{ display: 'flex', flexDirection: 'column', gap: 13 }}>
        {categories.map(function(cat) {
          return (
            <div key={cat.title} style={{ display: 'flex', alignItems: 'center', gap: 16 }}>
              <div style={{ display: 'flex', fontSize: 11, fontWeight: 700, color: cat.color, letterSpacing: '0.8px', width: 108, flexShrink: 0 }}>
                {cat.title.toUpperCase()}
              </div>
              <div style={{ display: 'flex', flexWrap: 'wrap', gap: 8 }}>
                {cat.items.map(function(item) {
                  return (
                    <div key={item} style={{
                      display: 'flex', padding: '5px 14px', borderRadius: 8,
                      background: cat.color + '16', border: '1px solid ' + cat.color + '38',
                      color: 'rgba(235,232,255,0.92)', fontSize: 12.5, fontWeight: 600,
                    }}>{item}</div>
                  );
                })}
              </div>
            </div>
          );
        })}
      </div>
    </div>
  );
})()
```

---

### Published Language Models ([`@Maoseavik`](https://huggingface.co/Maoseavik))

| Model | Base Architecture | Method | Purpose |
| :--- | :--- | :--- | :--- |
| [**agri-qwen3b-lora**](https://huggingface.co/Maoseavik/agri-qwen3b-lora) | `Qwen2.5-3B-Instruct` | `SFT · TRL · LoRA` | Crop disease diagnosis & agricultural advisory |
| [**agrisystem-qwen2.5-3b-gguf**](https://huggingface.co/Maoseavik/agrisystem-qwen2.5-3b-gguf) | `Qwen2.5-3B-Instruct` | `Quantized GGUF` | Low-latency CPU & edge inference (`llama.cpp` / `Ollama`) |
| [**agrisystem-qwen2.5-3b-adapter**](https://huggingface.co/Maoseavik/agrisystem-qwen2.5-3b-adapter) | `Qwen2.5-3B-Instruct` | `PEFT Adapter` | Symptom-to-treatment domain reasoning |
| [**agri-expert-adapter**](https://huggingface.co/Maoseavik/agri-expert-adapter) | `Qwen2.5-1.5B-Instruct` | `PEFT · SafeTensors` | Lightweight conversational model for constrained hardware |

---

### Selected Projects

| Project | Stack | Description |
| :--- | :--- | :--- |
| [**Personal Portfolio**](https://seavik-gamma.vercel.app/) | `TypeScript` `React` `Tailwind CSS` `Vercel` | Personal ML engineering portfolio, credentials, and live project showcase. |
| [**ChhlatAI**](https://github.com/Seavik2142/ChhlatAI) | `Python` `FastAPI` `TypeScript` `PostgreSQL` | Unified omnichannel social-commerce AI copilot inbox with automated Bakong KHQR invoicing. |
| [**AgriSystem AI**](https://agricultureexp.space) | `Python` `PyTorch` `PEFT / LoRA` `Flask` | Domain-specific bilingual (Khmer/English) agricultural expert system powered by fine-tuned open-weight LLMs. |
| [**Digital Keys PRO**](https://mini-app-alpha-roan.vercel.app) | `TypeScript` `React` `Node.js` `PostgreSQL` | High-speed Telegram Mini App storefront for instant digital software key delivery. |
| [**School_Manage**](https://github.com/Seavik2142/School_Manage) | `Python` `PostgreSQL` `PL/pgSQL` | Modular academic and student records management platform with relational data workflows. |

---

### Top Languages

```aura width=860 height=120
(function() {
  var langs = (github && github.languages && github.languages.length > 0)
    ? github.languages.slice(0, 6)
    : [
        { name: 'Python', percentage: 36, color: '#3572A5' },
        { name: 'TypeScript', percentage: 28, color: '#3178C6' },
        { name: 'JavaScript', percentage: 20, color: '#f1e05a' },
        { name: 'HTML', percentage: 8, color: '#e34c26' },
        { name: 'PHP', percentage: 4, color: '#4F5D95' },
        { name: 'Dart', percentage: 4, color: '#00B4AB' },
      ];

  return (
    <div style={{
      width: '100%', height: '100%', background: '#09090e',
      display: 'flex', flexDirection: 'column', justifyContent: 'center',
      padding: '20px 30px', gap: 14, fontFamily: 'Inter',
      borderRadius: 16,
      position: 'relative', overflow: 'hidden',
    }}>
      <style>{`
        @keyframes lang-drift { 0%, 100% { transform: translateX(0px); opacity: 0.6; } 50% { transform: translateX(240px); opacity: 0.95; } }
        #lg-orb { animation: lang-drift 12s ease-in-out infinite; }
      `}</style>
      <svg width="860" height="120" viewBox="0 0 860 120" style={{ position: 'absolute', top: 0, left: 0 }}>
        <defs>
          <radialGradient id="lgg1" cx="50%" cy="50%" r="50%">
            <stop offset="0%" stopColor="rgba(56,189,248,0.36)" />
            <stop offset="75%" stopColor="rgba(56,189,248,0)" />
          </radialGradient>
          <linearGradient id="lg-beam" x1="0" y1="0" x2="1" y2="1">
            <stop offset="0%" stopColor="#34d399" />
            <stop offset="50%" stopColor="#38bdf8" />
            <stop offset="100%" stopColor="#a78bfa" />
          </linearGradient>
        </defs>
        <ellipse id="lg-orb" cx="200" cy="115" rx="220" ry="110" fill="url(#lgg1)" />
        <rect x="1" y="1" width="858" height="118" rx="15" fill="none" stroke="rgba(148,163,184,0.2)" strokeWidth="1.2" />
        <rect x="1" y="1" width="858" height="118" rx="15" fill="none" stroke="url(#lg-beam)" strokeWidth="1.9" strokeDasharray="220 1730" strokeLinecap="round" opacity="0.9">
          <animate attributeName="stroke-dashoffset" from="1950" to="0" dur="9.5s" repeatCount="indefinite" />
        </rect>
      </svg>

      <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'center' }}>
        <span style={{ fontSize: 10, fontWeight: 700, color: 'rgba(180,170,220,0.55)', letterSpacing: '3px' }}>
          LIVE TOP LANGUAGES
        </span>
        <span style={{ fontSize: 11, fontWeight: 600, color: 'rgba(180,170,220,0.55)' }}>
          Auto-synced via GitHub GraphQL
        </span>
      </div>

      <div style={{ display: 'flex', width: '100%', height: 10, borderRadius: 999, overflow: 'hidden', background: 'rgba(255,255,255,0.06)' }}>
        {langs.map(function(l) {
          return (
            <div key={l.name} style={{
              display: 'flex',
              width: l.percentage + '%',
              height: '100%',
              background: l.color || '#38bdf8',
            }} />
          );
        })}
      </div>

      <div style={{ display: 'flex', flexWrap: 'wrap', gap: 18, alignItems: 'center' }}>
        {langs.map(function(l) {
          return (
            <div key={l.name} style={{ display: 'flex', alignItems: 'center', gap: 6 }}>
              <div style={{ width: 9, height: 9, borderRadius: 99, background: l.color || '#38bdf8' }} />
              <span style={{ fontSize: 12, fontWeight: 600, color: 'rgba(235,232,255,0.88)' }}>{l.name}</span>
              <span style={{ fontSize: 12, fontWeight: 500, color: 'rgba(180,175,210,0.55)' }}>{l.percentage}%</span>
            </div>
          );
        })}
      </div>
    </div>
  );
})()
```
