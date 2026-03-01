<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>The Nurse Millionaire Project</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,600;0,700;1,400;1,600&family=DM+Sans:wght@300;400;500;600&family=DM+Serif+Display:ital@0;1&display=swap" rel="stylesheet">
<style>
  :root {
    --cream: #FAF6FF;
    --warm-white: #F7F2FF;
    --teal: #6B21A8;
    --teal-light: #9333EA;
    --teal-dark: #4A0E7A;
    --gold: #D4A843;
    --gold-light: #E8C572;
    --blush: #EDD9FF;
    --blush-dark: #D8B4FE;
    --charcoal: #1E1030;
    --mid: #6B5F7A;
    --light: #A89CB8;
    --bg: #FAF6FF;
  }

  * { margin: 0; padding: 0; box-sizing: border-box; }
  html { scroll-behavior: smooth; }

  body {
    background: var(--bg);
    color: var(--charcoal);
    font-family: 'DM Sans', sans-serif;
    overflow-x: hidden;
  }

  /* ===== NAV ===== */
  nav {
    position: fixed;
    top: 0; left: 0; right: 0;
    z-index: 500;
    padding: 20px 60px;
    display: flex;
    justify-content: space-between;
    align-items: center;
    background: rgba(250,246,255,0.94);
    backdrop-filter: blur(12px);
    border-bottom: 1px solid rgba(107,33,168,0.1);
    transition: box-shadow 0.3s;
  }

  nav.scrolled { box-shadow: 0 4px 30px rgba(0,0,0,0.06); }

  .nav-brand {
    display: flex;
    align-items: center;
    gap: 12px;
    text-decoration: none;
  }

  .nav-icon {
    width: 38px; height: 38px;
    background: var(--teal);
    border-radius: 50%;
    display: flex;
    align-items: center;
    justify-content: center;
    font-size: 18px;
  }

  .nav-name {
    font-family: 'DM Serif Display', serif;
    font-size: 17px;
    color: var(--charcoal);
    line-height: 1.2;
  }

  .nav-name span {
    display: block;
    font-family: 'DM Sans', sans-serif;
    font-size: 10px;
    letter-spacing: 2px;
    color: var(--teal);
    font-weight: 500;
    text-transform: uppercase;
  }

  .nav-links {
    display: flex;
    gap: 36px;
    list-style: none;
    align-items: center;
  }

  .nav-links a {
    color: var(--mid);
    text-decoration: none;
    font-size: 14px;
    font-weight: 500;
    transition: color 0.3s;
  }
  .nav-links a:hover { color: var(--teal); }

  .nav-cta {
    background: var(--teal) !important;
    color: white !important;
    padding: 10px 24px;
    border-radius: 50px;
    font-size: 13px !important;
    font-weight: 600 !important;
    transition: background 0.3s !important;
  }
  .nav-cta:hover { background: var(--teal-dark) !important; }

  /* ===== HERO ===== */
  .hero {
    min-height: 100vh;
    display: grid;
    grid-template-columns: 1fr 1fr;
    align-items: center;
    padding: 120px 60px 80px;
    gap: 60px;
    position: relative;
    overflow: hidden;
  }

  .hero::before {
    content: '';
    position: absolute;
    top: -100px; right: -100px;
    width: 600px; height: 600px;
    background: radial-gradient(circle, rgba(237,217,255,0.5) 0%, transparent 70%);
    border-radius: 50%;
    pointer-events: none;
  }

  .hero::after {
    content: '';
    position: absolute;
    bottom: -80px; left: -80px;
    width: 400px; height: 400px;
    background: radial-gradient(circle, rgba(107,33,168,0.08) 0%, transparent 70%);
    border-radius: 50%;
    pointer-events: none;
  }

  .hero-left { position: relative; z-index: 2; }

  .hero-badge {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    background: rgba(107,33,168,0.1);
    border: 1px solid rgba(107,33,168,0.2);
    color: var(--teal);
    padding: 8px 18px;
    border-radius: 50px;
    font-size: 12px;
    font-weight: 600;
    letter-spacing: 1px;
    text-transform: uppercase;
    margin-bottom: 28px;
    opacity: 0;
    animation: fadeUp 0.8s 0.2s ease forwards;
  }

  .hero-badge::before { content: '🩺'; font-size: 14px; }

  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(24px); }
    to { opacity: 1; transform: translateY(0); }
  }

  .hero h1 {
    font-family: 'Playfair Display', serif;
    font-size: clamp(42px, 5vw, 68px);
    font-weight: 700;
    line-height: 1.1;
    color: var(--charcoal);
    margin-bottom: 24px;
    opacity: 0;
    animation: fadeUp 0.8s 0.4s ease forwards;
  }

  .hero h1 em {
    font-style: italic;
    color: var(--teal);
  }

  .hero h1 .highlight {
    position: relative;
    display: inline-block;
  }
