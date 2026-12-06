```aura width=860 height=204 link="https://seavik-gamma.vercel.app/"
<div style={{
  width: '100%', height: '100%', background: '#08080c',
  display: 'flex', alignItems: 'center', fontFamily: 'Inter',
  position: 'relative', overflow: 'hidden', borderRadius: 18,
  border: '1px solid rgba(110,80,220,0.22)'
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

  <svg width="860" height="204" style={{ position: 'absolute', top: 0, left: 0 }}>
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

    <rect x="1" y="1" width="858" height="202" rx="18" fill="none" stroke="url(#hero-beam)" strokeWidth="1.8" strokeDasharray="240 1890" strokeLinecap="round" opacity="0.88">
      <animate attributeName="stroke-dashoffset" from="2130" to="0" dur="10s" repeatCount="indefinite" />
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
        <svg width="8" height="8" viewBox="0 0 8 8">
          <circle id="status-dot" cx="4" cy="4" r="3.5" fill="#34d399" />
        </svg>
        <span style={{ color: '#6ee7b7', fontSize: 11, fontWeight: 600 }}>Open to ML Roles</span>
      </div>
    </div>
    <div style={{ display: 'flex', fontSize: 15, color: 'rgba(196,181,253,0.92)', fontWeight: 500, letterSpacing: '0.2px' }}>
      Machine Learning Engineer &amp; Data Science Developer · Phnom Penh, Cambodia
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

```aura width=152 height=46 link="https://seavik-gamma.vercel.app/" inline align=center
<div style={{ display: 'flex', alignItems: 'center', justifyContent: 'center', width: '100%', height: '100%' }}>
  <div style={{ display: 'flex', width: 140, height: 42 }}>
    <SocialMediaButton
      icon="https://cdn.simpleicons.org/vercel/ffffff"
      text="Portfolio"
      backgroundColor="#111116"
      width={140}
      height={42}
      gradientStops={[
        { offset: '0%', color: '#ffffff' },
        { offset: '15%', color: '#111116' },
        { offset: '50%', color: '#38bdf8' },
        { offset: '65%', color: '#a78bfa' },
        { offset: '85%', color: '#111116' },
        { offset: '100%', color: '#555555' },
      ]}
    />
  </div>
</div>
```

```aura width=176 height=46 link="https://huggingface.co/Maoseavik" inline align=center
<div style={{ display: 'flex', alignItems: 'center', justifyContent: 'center', width: '100%', height: '100%' }}>
  <div style={{ display: 'flex', width: 164, height: 42 }}>
    <SocialMediaButton
      icon="https://cdn.simpleicons.org/huggingface/FFD21E"
      text="Hugging Face"
      backgroundColor="#1c1608"
      width={164}
      height={42}
      gradientStops={[
        { offset: '0%', color: '#fde047' },
        { offset: '15%', color: '#1c1608' },
        { offset: '50%', color: '#f59e0b' },
        { offset: '65%', color: '#ffffff' },
        { offset: '85%', color: '#1c1608' },
        { offset: '100%', color: '#78350f' },
      ]}
    />
  </div>
</div>
```

```aura width=152 height=46 link="https://www.linkedin.com/in/mao-seavik-003a0a372" inline align=center
<div style={{ display: 'flex', alignItems: 'center', justifyContent: 'center', width: '100%', height: '100%' }}>
  <div style={{ display: 'flex', width: 140, height: 42 }}>
    <SocialMediaButton
      icon="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/linkedin/linkedin-original.svg"
      text="LinkedIn"
      backgroundColor="#0a1929"
      width={140}
      height={42}
      gradientStops={[
        { offset: '0%', color: '#38bdf8' },
        { offset: '15%', color: '#0a1929' },
        { offset: '50%', color: '#0ea5e9' },
        { offset: '65%', color: '#ffffff' },
        { offset: '85%', color: '#0a1929' },
        { offset: '100%', color: '#1e3a5f' },
      ]}
    />
  </div>
</div>
```

```aura width=148 height=46 link="https://github.com/Seavik2142" inline align=center
<div style={{ display: 'flex', alignItems: 'center', justifyContent: 'center', width: '100%', height: '100%' }}>
  <div style={{ display: 'flex', width: 136, height: 42 }}>
    <SocialMediaButton
      icon="https://cdn.simpleicons.org/github/ffffff"
      text="GitHub"
      backgroundColor="#141418"
      width={136}
      height={42}
      gradientStops={[
        { offset: '0%', color: '#ffffff' },
        { offset: '15%', color: '#141418' },
        { offset: '50%', color: '#34d399' },
        { offset: '65%', color: '#ffffff' },
        { offset: '85%', color: '#141418' },
        { offset: '100%', color: '#555555' },
      ]}
    />
  </div>
</div>
```

---

### About Me

Machine Learning Engineer based in Cambodia specializing in deep learning and open-source LLM fine-tuning (**PyTorch**, **TensorFlow**, **Hugging Face**, **LangChain**, **PEFT/LoRA**), end-to-end data science pipelines (**NumPy**, **Pandas**, **Scikit-learn**, **Matplotlib**, **Jupyter**), and production ML services built with **Python**, **FastAPI**, and **Streamlit**.

- **Portfolio:** [seavik-gamma.vercel.app](https://seavik-gamma.vercel.app/)
- **Education:** B.Sc. in Computer Studies (Software Development) — **Norton University** (`2024 — Present`)
- **Award:** Team Lead, **AI Expert System & Innovation Award** (`Sep 2026`)
- **Experience:** Backend Software Engineering Intern — **KRU IT Solution & ETEC Center** (`Oct 2026`)
- **Open-Source Models:** Published 4 domain-adapted language models on [Hugging Face (`@Maoseavik`)](https://huggingface.co/Maoseavik)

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
      width: '100%', height: '100%', background: '#08080c',
      display: 'flex', alignItems: 'center', justifyContent: 'center',
      fontFamily: 'Inter', borderRadius: 16,
      border: '1px solid rgba(110,80,220,0.2)',
      position: 'relative', overflow: 'hidden',
    }}>
      <style>{`
        @keyframes st-drift { 0%, 100% { transform: translateX(0px); opacity: 0.7; } 50% { transform: translateX(220px); opacity: 1; } }
        @keyframes st-drift-rev { 0%, 100% { transform: translateX(0px); opacity: 0.6; } 50% { transform: translateX(-200px); opacity: 0.95; } }
        #s-g1 { animation: st-drift 10s ease-in-out infinite; }
        #s-g2 { animation: st-drift-rev 12s ease-in-out infinite; }
      `}</style>
      <svg width="860" height="120" style={{ position: 'absolute', top: 0, left: 0 }}>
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
        <rect x="1" y="1" width="858" height="118" rx="16" fill="none" stroke="url(#st-beam)" strokeWidth="1.6" strokeDasharray="210 1750" strokeLinecap="round" opacity="0.85">
          <animate attributeName="stroke-dashoffset" from="1960" to="0" dur="11s" repeatCount="indefinite" />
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

### ML Engineering & Data Science Stack

```aura width=860 height=196
(function() {
  var categories = [
    {
      title: 'ML & LLMs',
      color: '#a78bfa',
      items: ['PyTorch', 'TensorFlow', 'Hugging Face', 'LangChain', 'PEFT / LoRA', 'GGUF'],
    },
    {
      title: 'Data Science',
      color: '#34d399',
      items: ['NumPy', 'Pandas', 'Scikit-learn', 'Matplotlib', 'Jupyter', 'Streamlit'],
    },
    {
      title: 'Backend & Ops',
      color: '#38bdf8',
      items: ['Python', 'FastAPI', 'Flask', 'TypeScript', 'PostgreSQL', 'Docker'],
    },
  ];

  return (
    <div style={{
      width: '100%', height: '100%', background: '#08080c',
      display: 'flex', flexDirection: 'column', justifyContent: 'center',
      padding: '22px 30px', gap: 15, fontFamily: 'Inter',
      borderRadius: 16, border: '1px solid rgba(110,80,220,0.2)',
      position: 'relative', overflow: 'hidden',
    }}>
      <style>{`
        @keyframes ts-f1 { 0%, 100% { transform: translateX(0px); opacity: 0.7; } 50% { transform: translateX(260px); opacity: 1; } }
        @keyframes ts-f2 { 0%, 100% { transform: translateX(0px); opacity: 0.65; } 50% { transform: translateX(-220px); opacity: 0.95; } }
        #ts-g1 { animation: ts-f1 11s ease-in-out infinite; }
        #ts-g2 { animation: ts-f2 13s ease-in-out infinite; }
      `}</style>
      <svg width="860" height="196" style={{ position: 'absolute', top: 0, left: 0 }}>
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
        <ellipse id="ts-g1" cx="180" cy="188" rx="250" ry="145" fill="url(#tsg1)" />
        <ellipse id="ts-g2" cx="680" cy="30" rx="220" ry="130" fill="url(#tsg2)" />
        <rect x="1" y="1" width="858" height="194" rx="16" fill="none" stroke="url(#ts-beam)" strokeWidth="1.6" strokeDasharray="240 1870" strokeLinecap="round" opacity="0.85">
          <animate attributeName="stroke-dashoffset" from="2110" to="0" dur="12s" repeatCount="indefinite" />
        </rect>
      </svg>

      <div style={{ display: 'flex', fontSize: 10, fontWeight: 700, color: 'rgba(180,170,220,0.55)', letterSpacing: '3px' }}>
        TECH STACK
      </div>
      <div style={{ display: 'flex', flexDirection: 'column', gap: 13 }}>
        {categories.map(function(cat) {
          return (
            <div key={cat.title} style={{ display: 'flex', alignItems: 'center', gap: 16 }}>
              <div style={{ display: 'flex', fontSize: 11, fontWeight: 700, color: cat.color, letterSpacing: '0.8px', width: 108 }}>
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
      width: '100%', height: '100%', background: '#08080c',
      display: 'flex', flexDirection: 'column', justifyContent: 'center',
      padding: '20px 30px', gap: 14, fontFamily: 'Inter',
      borderRadius: 16, border: '1px solid rgba(110,80,220,0.2)',
      position: 'relative', overflow: 'hidden',
    }}>
      <style>{`
        @keyframes lang-drift { 0%, 100% { transform: translateX(0px); opacity: 0.6; } 50% { transform: translateX(240px); opacity: 0.95; } }
        #lg-orb { animation: lang-drift 12s ease-in-out infinite; }
      `}</style>
      <svg width="860" height="120" style={{ position: 'absolute', top: 0, left: 0 }}>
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
        <rect x="1" y="1" width="858" height="118" rx="16" fill="none" stroke="url(#lg-beam)" strokeWidth="1.6" strokeDasharray="210 1750" strokeLinecap="round" opacity="0.85">
          <animate attributeName="stroke-dashoffset" from="1960" to="0" dur="10s" repeatCount="indefinite" />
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

<br />
<p align="center"><sub>powered by <a href="https://github.com/collectioneur/readme-aura">readme-aura</a></sub></p>
