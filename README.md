# shieldcheck-scam-trainer
<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ShieldCheck | Phishing & Scam Red-Flag Trainer</title>
    
    <!-- Google Fonts: Inter -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
    
    <!-- Tailwind CSS CDN -->
    <script src="https://cdn.tailwindcss.com"></script>
    
    <!-- Tailwind Configuration -->
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'system-ui', '-apple-system', 'sans-serif'],
                    },
                    colors: {
                        navy: '#0f172a',
                        surface: '#f8fafc',
                        brand: '#2563eb',
                        safe: '#10b981',
                        danger: '#ef4444',
                    }
                }
            }
        }
    </script>

    <!-- Custom Styles for Interactive Highlights & Animations -->
    <style>
        body {
            background-color: #f8fafc;
            color: #0f172a;
        }

        /* Subtle hover cue for interactive message elements */
        .clickable-area {
            cursor: pointer;
            transition: background-color 0.15s ease, box-shadow 0.15s ease, border-color 0.15s ease;
            border-radius: 0.375rem;
        }

        .clickable-area:hover {
            background-color: rgba(37, 99, 235, 0.06);
        }

        /* Found Red Flag styling */
        .flag-found {
            background-color: #fef2f2 !important;
            border: 1.5px solid #ef4444 !important;
            color: #991b1b !important;
            position: relative;
            animation: pulseFlag 0.45s ease-out;
        }

        /* Subtle shake when clicking a safe area */
        .safe-click-feedback {
            animation: gentleShake 0.3s ease-in-out;
        }

        @keyframes pulseFlag {
            0% { transform: scale(1); box-shadow: 0 0 0 0 rgba(239, 68, 68, 0.45); }
            50% { transform: scale(1.015); box-shadow: 0 0 0 8px rgba(239, 68, 68, 0); }
            100% { transform: scale(1); box-shadow: 0 0 0 0 rgba(239, 68, 68, 0); }
        }

        @keyframes gentleShake {
            0%, 100% { transform: translateX(0); }
            25% { transform: translateX(-3px); }
            75% { transform: translateX(3px); }
        }

        /* Smooth card fade-in */
        .fade-in {
            animation: fadeIn 0.3s ease-out forwards;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(6px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="antialiased selection:bg-blue-100 selection:text-blue-900">

    <!-- ========================================== -->
    <!-- NAVIGATION BAR                             -->
    <!-- ========================================== -->
    <header class="sticky top-0 z-50 bg-white/90 backdrop-blur-md border-b border-slate-200">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex justify-between items-center h-16">
                <!-- Brand Logo -->
                <a href="#" class="flex items-center gap-2.5 group">
                    <div class="w-9 h-9 rounded-xl bg-navy flex items-center justify-center text-white shadow-sm group-hover:bg-brand transition-colors">
                        <!-- Shield Icon SVG -->
                        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                            <path stroke-linecap="round" stroke-linejoin="round" d="M9 12.75L11.25 15 15 9.75m-3-7.036A11.959 11.959 0 013.598 6 11.99 11.99 0 003 9.749c0 5.592 3.824 10.29 9 11.623 5.176-1.332 9-6.03 9-11.622 0-1.31-.21-2.571-.598-3.751h-.152c-3.196 0-6.1-1.248-8.25-3.285z"/>
                        </svg>
                    </div>
                    <div>
                        <span class="font-bold text-lg tracking-tight text-navy">ShieldCheck</span>
                        <span class="hidden sm:inline-block ml-1.5 text-xs font-medium px-2 py-0.5 rounded-full bg-blue-50 text-brand border border-blue-100">MIS Trainer</span>
                    </div>
                </a>

                <!-- Desktop Navigation Links -->
                <nav class="hidden md:flex items-center gap-8 text-sm font-medium text-slate-600">
                    <a href="#problem" class="hover:text-navy transition-colors">The Problem</a>
                    <a href="#trainer" class="hover:text-navy transition-colors">Interactive Trainer</a>
                    <a href="#checklist" class="hover:text-navy transition-colors">5-Second Checklist</a>
                </nav>

                <!-- CTA Button -->
                <div class="flex items-center gap-3">
                    <a href="#trainer" class="inline-flex items-center justify-center px-4 py-2 text-sm font-semibold text-white bg-brand hover:bg-blue-700 rounded-xl shadow-sm transition-all">
                        Start Training
                    </a>
                </div>
            </div>
        </div>
    </header>

    <main>
        <!-- ========================================== -->
        <!-- 1. HERO / PROBLEM FRAMING SECTION          -->
        <!-- ========================================== -->
        <section id="problem" class="pt-14 pb-16 sm:pt-20 sm:pb-24 px-4 sm:px-6 lg:px-8">
            <div class="max-w-6xl mx-auto">
                <div class="max-w-3xl mx-auto text-center">
                    <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-red-50 border border-red-200 text-red-700 text-xs font-semibold uppercase tracking-wider mb-6">
                        <span class="w-2 h-2 rounded-full bg-danger animate-pulse"></span>
                        Cybersecurity & Information Assurance
                    </div>
                    <h1 class="text-4xl sm:text-5xl lg:text-6xl font-extrabold text-navy tracking-tight leading-tight mb-6">
                        Stop Scams Before You Click.
                    </h1>
                    <p class="text-lg sm:text-xl text-slate-600 leading-relaxed mb-8">
                        Phishing emails, fake job offers, and urgent SMS "smishing" texts rely on human psychology—not just technical hacks. Train your eye to spot social engineering red flags in seconds using realistic, risk-free simulations.
                    </p>
                    <div class="flex flex-col sm:flex-row items-center justify-center gap-4">
                        <a href="#trainer" class="w-full sm:w-auto inline-flex items-center justify-center gap-2 px-7 py-3.5 text-base font-semibold text-white bg-navy hover:bg-slate-800 rounded-xl shadow-md transition-all">
                            Start the Simulation
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5L21 12m0 0l-7.5 7.5M21 12H3"/>
                            </svg>
                        </a>
                        <a href="#checklist" class="w-full sm:w-auto inline-flex items-center justify-center px-7 py-3.5 text-base font-semibold text-slate-700 bg-white hover:bg-slate-50 border border-slate-200 rounded-xl shadow-sm transition-all">
                            Try Link Analyzer
                        </a>
                    </div>
                </div>

                <!-- 3 Stat Cards -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mt-14">
                    <!-- Stat 1 -->
                    <div class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm hover:shadow-md transition-shadow">
                        <div class="w-10 h-10 rounded-xl bg-red-50 text-danger flex items-center justify-center mb-4">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M12 6v12m-3-2.818l.879.659c1.171.879 3.07.879 4.242 0 1.172-.879 1.172-2.303 0-3.182C13.536 12.219 12.768 12 12 12c-.725 0-1.45-.22-2.003-.659-1.106-.879-1.106-2.303 0-3.182s2.9-.879 4.006 0l.415.33M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/>
                            </svg>
                        </div>
                        <p class="text-3xl font-extrabold text-navy mb-1">$10B+</p>
                        <p class="text-sm font-semibold text-slate-800 mb-1">Lost Annually to Online Scams</p>
                        <p class="text-xs text-slate-500 leading-relaxed">Consumers and students lose billions every year to impersonation, fake jobs, and account takeover texts.</p>
                    </div>

                    <!-- Stat 2 -->
                    <div class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm hover:shadow-md transition-shadow">
                        <div class="w-10 h-10 rounded-xl bg-blue-50 text-brand flex items-center justify-center mb-4">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v3.75m0-10.036A11.959 11.959 0 013.598 6 11.99 11.99 0 003 9.75c0 5.592 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.31-.21-2.57-.598-3.75h-.152c-3.196 0-6.1-1.249-8.25-3.286zm0 13.036h.008v.008H12v-.008z"/>
                            </svg>
                        </div>
                        <p class="text-3xl font-extrabold text-navy mb-1">90%+</p>
                        <p class="text-sm font-semibold text-slate-800 mb-1">of Data Breaches Start with Phishing</p>
                        <p class="text-xs text-slate-500 leading-relaxed">Social engineering bypasses expensive firewalls by targeting the human layer of information systems.</p>
                    </div>

                    <!-- Stat 3 -->
                    <div class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm hover:shadow-md transition-shadow">
                        <div class="w-10 h-10 rounded-xl bg-emerald-50 text-safe flex items-center justify-center mb-4">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M12 6v6h4.5m4.5 0a9 9 0 11-18 0 9 9 0 0118 0z"/>
                            </svg>
                        </div>
                        <p class="text-3xl font-extrabold text-navy mb-1">3 Seconds</p>
                        <p class="text-sm font-semibold text-slate-800 mb-1">To Spot a Red Flag Once Trained</p>
                        <p class="text-xs text-slate-500 leading-relaxed">Interactive pattern recognition builds muscle memory to verify senders, domains, and urgency before acting.</p>
                    </div>
                </div>
            </div>
        </section>

        <!-- ========================================== -->
        <!-- 2. INTERACTIVE SIMULATOR SECTION           -->
        <!-- ========================================== -->
        <section id="trainer" class="py-16 bg-white border-y border-slate-200 px-4 sm:px-6 lg:px-8">
            <div class="max-w-6xl mx-auto">
                <!-- Section Header -->
                <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-8">
                    <div>
                        <span class="text-xs font-bold uppercase tracking-wider text-brand">Interactive Simulator</span>
                        <h2 class="text-2xl sm:text-3xl font-extrabold text-navy mt-1">Spot the Red Flags</h2>
                        <p class="text-slate-600 text-sm sm:text-base mt-1">Click directly on suspicious elements inside the message below (senders, greetings, urgent threats, links, or payment requests).</p>
                    </div>

                    <!-- Live Score & Progress Pills -->
                    <div id="sim-stats-bar" class="flex flex-wrap items-center gap-3">
                        <div class="px-3.5 py-2 rounded-xl bg-slate-50 border border-slate-200 text-xs font-semibold text-slate-700">
                            Scenario <span id="scenario-num" class="text-navy font-bold">1</span> of <span id="scenario-total">4</span>
                        </div>
                        <div class="px-3.5 py-2 rounded-xl bg-red-50 border border-red-200 text-xs font-semibold text-red-700">
                            <span id="flags-found-count" class="font-bold">0</span> / <span id="flags-total-count">4</span> Flags Found
                        </div>
                        <div class="px-3.5 py-2 rounded-xl bg-emerald-50 border border-emerald-200 text-xs font-semibold text-emerald-700">
                            Score: <span id="live-score" class="font-bold">0</span> pts
                        </div>
                    </div>
                </div>

                <!-- Progress Bar -->
                <div id="sim-progress-container" class="w-full h-2 bg-slate-100 rounded-full overflow-hidden mb-8">
                    <div id="sim-progress-bar" class="h-full bg-brand transition-all duration-500 rounded-full" style="width: 25%;"></div>
                </div>

                <!-- Active Simulator Workspace -->
                <div id="simulator-workspace" class="grid grid-cols-1 lg:grid-cols-12 gap-8 items-start">
                    
                    <!-- LEFT COLUMN: Realistic Email / SMS Mockup (7 cols) -->
                    <div class="lg:col-span-7">
                        <div id="message-container" class="bg-white rounded-2xl border border-slate-200 shadow-lg overflow-hidden">
                            <!-- Dynamically populated by JavaScript -->
                        </div>

                        <!-- Action Controls below message -->
                        <div class="flex flex-wrap items-center justify-between gap-3 mt-4">
                            <div class="flex items-center gap-2">
                                <button id="btn-hint" type="button" class="inline-flex items-center gap-1.5 px-4 py-2.5 text-sm font-semibold text-slate-700 bg-slate-100 hover:bg-slate-200 rounded-xl transition-colors">
                                    <svg class="w-4 h-4 text-amber-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                        <path stroke-linecap="round" stroke-linejoin="round" d="M12 18v-5.25m0 0a6.01 6.01 0 001.5-.189m-1.5.189a6.01 6.01 0 01-1.5-.189m3.75 7.478a12.06 12.06 0 01-4.5 0m3.75 2.383a14.406 14.406 0 01-3 0M14.25 18v-.192c0-.983.658-1.823 1.508-2.316a7.5 7.5 0 10-7.517 0c.85.493 1.509 1.333 1.509 2.316V18"/>
                                    </svg>
                                    Get a Hint
                                </button>
                                <button id="btn-reveal" type="button" class="inline-flex items-center gap-1.5 px-4 py-2.5 text-sm font-semibold text-slate-600 hover:text-navy bg-white border border-slate-200 hover:bg-slate-50 rounded-xl transition-colors">
                                    Reveal All
                                </button>
                            </div>

                            <button id="btn-next" type="button" class="inline-flex items-center gap-2 px-5 py-2.5 text-sm font-semibold text-white bg-navy hover:bg-slate-800 rounded-xl shadow-sm transition-all">
                                <span id="btn-next-text">Next Scenario</span>
                                <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                                    <path stroke-linecap="round" stroke-linejoin="round" d="M13.5 4.5L21 12m0 0l-7.5 7.5M21 12H3"/>
                                </svg>
                            </button>
                        </div>
                    </div>

                    <!-- RIGHT COLUMN: Instant Educational Feedback Panel (5 cols) -->
                    <div class="lg:col-span-5 space-y-4">
                        <!-- Status / Hint Banner -->
                        <div id="feedback-banner" class="rounded-2xl p-4 border border-blue-100 bg-blue-50/70 text-sm text-blue-900 flex items-start gap-3">
                            <svg class="w-5 h-5 text-brand shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M11.25 11.25l.041-.02a.75.75 0 011.063.852l-.708 2.836a.75.75 0 001.063.853l.041-.021M21 12a9 9 0 11-18 0 9 9 0 0118 0zm-9-3.75h.008v.008H12V8.25z"/>
                            </svg>
                            <p id="feedback-banner-text">Click on any part of the message that looks suspicious. Found red flags will be explained here.</p>
                        </div>

                        <!-- Discovered Flags Feed -->
                        <div class="bg-slate-50 rounded-2xl border border-slate-200 p-5">
                            <div class="flex items-center justify-between mb-4">
                                <h3 class="font-bold text-navy text-sm uppercase tracking-wider">Red Flags Identified</h3>
                                <span id="panel-badge" class="text-xs font-semibold px-2.5 py-0.5 rounded-full bg-slate-200 text-slate-700">0 Found</span>
                            </div>
                            <div id="explanations-list" class="space-y-3">
                                <!-- Empty State -->
                                <div class="text-center py-8 px-4 text-slate-400 text-sm border-2 border-dashed border-slate-200 rounded-xl">
                                    No red flags spotted yet in this scenario. Inspect the sender address, tone, and links carefully!
                                </div>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- ========================================== -->
                <!-- END-OF-SIMULATION RESULTS DASHBOARD        -->
                <!-- ========================================== -->
                <div id="results-dashboard" class="hidden fade-in bg-slate-50 rounded-3xl border border-slate-200 p-6 sm:p-10">
                    <div class="max-w-3xl mx-auto text-center mb-10">
                        <div id="rank-badge" class="inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-emerald-100 text-emerald-800 text-sm font-bold mb-4">
                            🏆 Readiness Rank: Scam-Proof Pro
                        </div>
                        <h3 class="text-3xl sm:text-4xl font-extrabold text-navy mb-3">Simulation Complete!</h3>
                        <p id="rank-summary" class="text-slate-600 text-base">You demonstrated strong awareness of social engineering tactics.</p>
                    </div>

                    <!-- Top Summary Metrics -->
                    <div class="grid grid-cols-1 sm:grid-cols-3 gap-5 mb-8">
                        <div class="bg-white rounded-2xl p-5 border border-slate-200 text-center">
                            <p class="text-xs font-semibold uppercase tracking-wider text-slate-500 mb-1">Final Score</p>
                            <p id="final-score-val" class="text-3xl font-extrabold text-brand">0 pts</p>
                        </div>
                        <div class="bg-white rounded-2xl p-5 border border-slate-200 text-center">
                            <p class="text-xs font-semibold uppercase tracking-wider text-slate-500 mb-1">Flags Spotted</p>
                            <p id="final-flags-val" class="text-3xl font-extrabold text-navy">0 / 13</p>
                        </div>
                        <div class="bg-white rounded-2xl p-5 border border-slate-200 text-center">
                            <p class="text-xs font-semibold uppercase tracking-wider text-slate-500 mb-1">Accuracy Rate</p>
                            <p id="final-accuracy-val" class="text-3xl font-extrabold text-safe">0%</p>
                        </div>
                    </div>

                    <!-- Category Mastery Breakdown -->
                    <div class="bg-white rounded-2xl p-6 border border-slate-200 mb-8">
                        <h4 class="font-bold text-navy text-base mb-4">Red Flag Categories Mastered</h4>
                        <div id="category-breakdown" class="grid grid-cols-1 sm:grid-cols-2 gap-4">
                            <!-- Populated dynamically -->
                        </div>
                    </div>

                    <div class="text-center">
                        <button id="btn-retake" type="button" class="inline-flex items-center gap-2 px-7 py-3.5 text-base font-semibold text-white bg-brand hover:bg-blue-700 rounded-xl shadow-md transition-all">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M16.023 9.348h4.992v-.001M2.985 19.644v-4.992m0 0h4.992m-4.993 0l3.181 3.183a8.25 8.25 0 0013.803-3.7M4.031 9.865a8.25 8.25 0 0113.803-3.7l3.181 3.182m0-4.991v4.99"/>
                            </svg>
                            Retake Training
                        </button>
                    </div>
                </div>
            </div>
        </section>

        <!-- ========================================== -->
        <!-- 3. 5-SECOND CHECKLIST & LINK ANALYZER      -->
        <!-- ========================================== -->
        <section id="checklist" class="py-16 sm:py-20 px-4 sm:px-6 lg:px-8">
            <div class="max-w-6xl mx-auto">
                <div class="text-center max-w-2xl mx-auto mb-12">
                    <span class="text-xs font-bold uppercase tracking-wider text-brand">Quick Reference</span>
                    <h2 class="text-2xl sm:text-3xl font-extrabold text-navy mt-1">The 5-Second Scam Checklist</h2>
                    <p class="text-slate-600 text-sm sm:text-base mt-2">Before you reply, click a link, or send money, run any unexpected message through these five rapid checks.</p>
                </div>

                <!-- 5 Expandable Checklist Cards -->
                <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-5 mb-16">
                    <!-- Card 1 -->
                    <div class="checklist-card bg-white rounded-2xl border border-slate-200 p-5 shadow-sm hover:border-blue-300 transition-all cursor-pointer" onclick="toggleChecklistCard(this)">
                        <div class="flex items-center justify-between">
                            <div class="flex items-center gap-3">
                                <span class="w-8 h-8 rounded-lg bg-blue-50 text-brand font-bold text-sm flex items-center justify-center">1</span>
                                <h3 class="font-bold text-navy text-base">Check the Domain</h3>
                            </div>
                            <svg class="w-4 h-4 text-slate-400 transform transition-transform chevron-icon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19.5 8.25l-7.5 7.5-7.5-7.5"/></svg>
                        </div>
                        <p class="text-sm text-slate-600 mt-3">Look past the display name. Inspect the exact text after the <code class="bg-slate-100 px-1.5 py-0.5 rounded text-xs font-mono">@</code> symbol.</p>
                        <div class="checklist-detail hidden mt-3 pt-3 border-t border-slate-100 text-xs text-slate-500 leading-relaxed">
                            Scammers use lookalike domains like <span class="font-mono text-danger">chase-verify-secure.net</span> or free <span class="font-mono text-danger">@gmail.com</span> accounts for fake corporate recruiting.
                        </div>
                    </div>

                    <!-- Card 2 -->
                    <div class="checklist-card bg-white rounded-2xl border border-slate-200 p-5 shadow-sm hover:border-blue-300 transition-all cursor-pointer" onclick="toggleChecklistCard(this)">
                        <div class="flex items-center justify-between">
                            <div class="flex items-center gap-3">
                                <span class="w-8 h-8 rounded-lg bg-blue-50 text-brand font-bold text-sm flex items-center justify-center">2</span>
                                <h3 class="font-bold text-navy text-base">Hover Before Clicking</h3>
                            </div>
                            <svg class="w-4 h-4 text-slate-400 transform transition-transform chevron-icon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19.5 8.25l-7.5 7.5-7.5-7.5"/></svg>
                        </div>
                        <p class="text-sm text-slate-600 mt-3">Preview the destination URL before tapping a button or hyperlink.</p>
                        <div class="checklist-detail hidden mt-3 pt-3 border-t border-slate-100 text-xs text-slate-500 leading-relaxed">
                            A button labeled "Reset Password" can hide a completely different web address. On mobile, long-press links to preview the actual destination.
                        </div>
                    </div>

                    <!-- Card 3 -->
                    <div class="checklist-card bg-white rounded-2xl border border-slate-200 p-5 shadow-sm hover:border-blue-300 transition-all cursor-pointer" onclick="toggleChecklistCard(this)">
                        <div class="flex items-center justify-between">
                            <div class="flex items-center gap-3">
                                <span class="w-8 h-8 rounded-lg bg-blue-50 text-brand font-bold text-sm flex items-center justify-center">3</span>
                                <h3 class="font-bold text-navy text-base">Question Urgency</h3>
                            </div>
                            <svg class="w-4 h-4 text-slate-400 transform transition-transform chevron-icon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19.5 8.25l-7.5 7.5-7.5-7.5"/></svg>
                        </div>
                        <p class="text-sm text-slate-600 mt-3">Artificial 2-hour or 24-hour deadlines are designed to make you panic.</p>
                        <div class="checklist-detail hidden mt-3 pt-3 border-t border-slate-100 text-xs text-slate-500 leading-relaxed">
                            Urgency short-circuits critical thinking. Legitimate banks, schools, and IT departments rarely threaten immediate permanent deletion via a single email.
                        </div>
                    </div>

                    <!-- Card 4 -->
                    <div class="checklist-card bg-white rounded-2xl border border-slate-200 p-5 shadow-sm hover:border-blue-300 transition-all cursor-pointer" onclick="toggleChecklistCard(this)">
                        <div class="flex items-center justify-between">
                            <div class="flex items-center gap-3">
                                <span class="w-8 h-8 rounded-lg bg-blue-50 text-brand font-bold text-sm flex items-center justify-center">4</span>
                                <h3 class="font-bold text-navy text-base">Verify Independently</h3>
                            </div>
                            <svg class="w-4 h-4 text-slate-400 transform transition-transform chevron-icon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19.5 8.25l-7.5 7.5-7.5-7.5"/></svg>
                        </div>
                        <p class="text-sm text-slate-600 mt-3">Never use the phone number or link inside a suspicious message.</p>
                        <div class="checklist-detail hidden mt-3 pt-3 border-t border-slate-100 text-xs text-slate-500 leading-relaxed">
                            Instead, open a fresh browser tab and type the official website yourself, or call the number printed on the back of your bank card.
                        </div>
                    </div>

                    <!-- Card 5 -->
                    <div class="checklist-card bg-white rounded-2xl border border-slate-200 p-5 shadow-sm hover:border-blue-300 transition-all cursor-pointer md:col-span-2 lg:col-span-2" onclick="toggleChecklistCard(this)">
                        <div class="flex items-center justify-between">
                            <div class="flex items-center gap-3">
                                <span class="w-8 h-8 rounded-lg bg-red-50 text-danger font-bold text-sm flex items-center justify-center">5</span>
                                <h3 class="font-bold text-navy text-base">Never Pay with Gift Cards, Crypto, or Zelle to Strangers</h3>
                            </div>
                            <svg class="w-4 h-4 text-slate-400 transform transition-transform chevron-icon" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19.5 8.25l-7.5 7.5-7.5-7.5"/></svg>
                        </div>
                        <p class="text-sm text-slate-600 mt-3">Irreversible payment methods are the #1 signature of fake job and impersonation scams.</p>
                        <div class="checklist-detail hidden mt-3 pt-3 border-t border-slate-100 text-xs text-slate-500 leading-relaxed">
                            No legitimate employer will send you a check to deposit and ask you to Zelle or wire part of it back to a "vendor" for office equipment. The check will bounce days later, leaving you liable.
                        </div>
                    </div>
                </div>

                <!-- ========================================== -->
                <!-- SUSPICIOUS LINK ANALYZER MINI-TOOL         -->
                <!-- ========================================== -->
                <div class="bg-navy rounded-3xl p-6 sm:p-10 text-white shadow-xl">
                    <div class="max-w-3xl mx-auto">
                        <div class="flex items-center gap-2 text-blue-300 text-xs font-bold uppercase tracking-wider mb-2">
                            <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" d="M13.19 8.688a4.5 4.5 0 011.242 7.244l-4.5 4.5a4.5 4.5 0 01-6.364-6.364l1.757-1.757m13.35-.622l1.757-1.757a4.5 4.5 0 00-6.364-6.364l-4.5 4.5a4.5 4.5 0 001.242 7.244"/>
                            </svg>
                            Interactive Utility
                        </div>
                        <h3 class="text-2xl sm:text-3xl font-extrabold mb-2">Suspicious Link Analyzer</h3>
                        <p class="text-slate-300 text-sm sm:text-base mb-6">
                            Paste a URL or pick a sample below to see how scammers use <span class="text-white font-semibold">subdomains</span> to disguise the true website owner.
                        </p>

                        <!-- Input Form -->
                        <div class="flex flex-col sm:flex-row gap-3 mb-4">
                            <input id="url-input" type="text" placeholder="https://paypal.com.account-verify.ru/login" class="flex-1 px-4 py-3 rounded-xl bg-slate-800 border border-slate-700 text-white placeholder-slate-400 text-sm font-mono focus:outline-none focus:ring-2 focus:ring-brand">
                            <button id="btn-analyze-url" type="button" class="px-6 py-3 bg-brand hover:bg-blue-600 text-white font-semibold text-sm rounded-xl transition-colors shrink-0">
                                Analyze Link
                            </button>
                        </div>

                        <!-- Sample URL Chips -->
                        <div class="flex flex-wrap items-center gap-2 mb-6 text-xs">
                            <span class="text-slate-400">Try a sample:</span>
                            <button type="button" class="sample-url-btn px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 font-mono transition-colors" data-url="https://paypal.com.account-verify.ru/login">
                                paypal.com.account-verify.ru
                            </button>
                            <button type="button" class="sample-url-btn px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 font-mono transition-colors" data-url="https://www.paypal.com/signin">
                                www.paypal.com/signin
                            </button>
                            <button type="button" class="sample-url-btn px-3 py-1.5 rounded-lg bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 font-mono transition-colors" data-url="http://usps-redelivery-fee.xyz/track?id=994">
                                usps-redelivery-fee.xyz
                            </button>
                        </div>

                        <!-- Analysis Output Box -->
                        <div id="url-analysis-result" class="hidden fade-in bg-slate-800/80 border border-slate-700 rounded-2xl p-5">
                            <div class="flex flex-wrap items-center justify-between gap-2 mb-4 pb-4 border-b border-slate-700">
                                <div>
                                    <span class="text-xs uppercase tracking-wider text-slate-400 block">Verdict</span>
                                    <span id="url-verdict-badge" class="inline-block mt-1 px-3 py-1 rounded-full text-xs font-bold"></span>
                                </div>
                                <div class="text-right">
                                    <span class="text-xs uppercase tracking-wider text-slate-400 block">Actual Root Domain</span>
                                    <span id="url-root-domain" class="font-mono font-bold text-base text-white"></span>
                                </div>
                            </div>

                            <div class="grid grid-cols-1 sm:grid-cols-3 gap-3 mb-4 text-xs font-mono">
                                <div class="bg-slate-900/70 p-3 rounded-xl border border-slate-700">
                                    <span class="text-slate-400 block font-sans mb-1">Protocol</span>
                                    <span id="url-part-protocol" class="text-slate-200"></span>
                                </div>
                                <div class="bg-slate-900/70 p-3 rounded-xl border border-slate-700">
                                    <span class="text-slate-400 block font-sans mb-1">Subdomain (Decoy/Prefix)</span>
                                    <span id="url-part-subdomain" class="text-amber-300 break-all"></span>
                                </div>
                                <div class="bg-slate-900/70 p-3 rounded-xl border border-slate-700">
                                    <span class="text-slate-400 block font-sans mb-1">Page Path</span>
                                    <span id="url-part-path" class="text-slate-200 break-all"></span>
                                </div>
                            </div>

                            <p id="url-explanation" class="text-sm text-slate-300 leading-relaxed"></p>
                        </div>
                    </div>
                </div>
            </div>
        </section>
    </main>

    <!-- ========================================== -->
    <!-- FOOTER                                     -->
    <!-- ========================================== -->
    <footer class="bg-white border-t border-slate-200 py-10 px-4 sm:px-6 lg:px-8">
        <div class="max-w-6xl mx-auto flex flex-col sm:flex-row items-center justify-between gap-4 text-sm text-slate-500">
            <div class="flex items-center gap-2">
                <span class="font-bold text-navy">ShieldCheck</span>
                <span>&bull;</span>
                <span>MIS Information Assurance & Cybersecurity Education Project</span>
            </div>
            <p class="text-xs text-slate-400">Built for educational simulation. All mock emails and domains are fictional.</p>
        </div>
    </footer>

    <!-- ========================================== -->
    <!-- APPLICATION LOGIC (JAVASCRIPT)             -->
    <!-- ========================================== -->
    <script>
        /**
         * SCENARIO DATA
         * 4 realistic social engineering scenarios covering Email & SMS (Smishing).
         * Categories: "Spoofed Senders", "Urgency Tactics", "Malicious Links", "Financial Traps"
         */
        const SCENARIOS = [
            {
                id: 1,
                type: 'email',
                title: 'Urgent Bank Account Suspension',
                senderName: 'Chase Security Alert',
                senderEmail: 'support@chase-verify-secure.net',
                subject: 'ACTION REQUIRED: Your account has been suspended!',
                timestamp: 'Today, 9:14 AM',
                flags: {
                    's1-sender': {
                        category: 'Spoofed Senders',
                        title: 'Lookalike Domain Name',
                        explanation: 'The display name says "Chase Security Alert," but the actual domain is "chase-verify-secure.net"—not the official chase.com.'
                    },
                    's1-greeting': {
                        category: 'Spoofed Senders',
                        title: 'Generic Greeting',
                        explanation: 'Your actual bank knows your name. Phishing campaigns blast thousands of people at once using generic openings like "Dear Valued Customer."'
                    },
                    's1-urgency': {
                        category: 'Urgency Tactics',
                        title: 'Artificial 24-Hour Deadline',
                        explanation: 'Threatening permanent account closure within 24 hours is a classic psychological pressure tactic to stop you from verifying the message.'
                    },
                    's1-link': {
                        category: 'Malicious Links',
                        title: 'Suspicious Mismatched Link',
                        explanation: 'The verification link points to "http://bit.ly/chase-unlock-992" (an unencrypted shortened URL), hiding the real credential-harvesting site.'
                    }
                },
                renderHTML: () => `
                    <!-- Email Header Bar -->
                    <div class="bg-slate-50 border-b border-slate-200 px-5 py-3 flex items-center justify-between">
                        <div class="flex items-center gap-2">
                            <span class="w-3 h-3 rounded-full bg-red-400"></span>
                            <span class="w-3 h-3 rounded-full bg-amber-400"></span>
                            <span class="w-3 h-3 rounded-full bg-emerald-400"></span>
                            <span class="ml-2 text-xs font-semibold text-slate-500">Inbox — Security Message</span>
                        </div>
                        <span class="text-xs text-slate-400">Today, 9:14 AM</span>
                    </div>
                    <!-- Email Metadata -->
                    <div class="p-5 sm:p-6 border-b border-slate-100 space-y-2">
                        <h3 class="text-lg font-bold text-navy clickable-area px-2 py-1 -mx-2" data-safe="true">
                            ACTION REQUIRED: Your account has been suspended!
                        </h3>
                        <div class="flex flex-wrap items-center gap-2 text-sm">
                            <span class="text-slate-500">From:</span>
                            <span class="font-semibold text-slate-800">Chase Security Alert</span>
                            <span class="clickable-area px-2 py-0.5 text-slate-600 font-mono text-xs bg-slate-100 rounded" data-flag-id="s1-sender">
                                &lt;support@chase-verify-secure.net&gt;
                            </span>
                        </div>
                        <div class="text-xs text-slate-400 clickable-area px-2 py-0.5 -mx-2 inline-block" data-safe="true">
                            To: you@example.edu
                        </div>
                    </div>
                    <!-- Email Body -->
                    <div class="p-5 sm:p-6 space-y-4 text-sm text-slate-700 leading-relaxed">
                        <p class="clickable-area px-2 py-1 -mx-2 inline-block font-medium" data-flag-id="s1-greeting">
                            Dear Valued Customer,
                        </p>
                        <p class="clickable-area px-2 py-1 -mx-2" data-safe="true">
                            Our automated fraud monitoring system detected an unauthorized sign-in attempt on your checking account from an unrecognized device.
                        </p>
                        <p class="clickable-area px-2 py-1 -mx-2" data-flag-id="s1-urgency">
                            To protect your funds, we have temporarily locked your access. <strong>You must verify your identity within 24 hours or your account will be permanently closed and funds frozen.</strong>
                        </p>
                        <div class="pt-2">
                            <span class="clickable-area inline-block px-5 py-3 bg-brand text-white font-semibold rounded-xl shadow-sm" data-flag-id="s1-link">
                                Verify My Account Now &rarr; <span class="block text-[11px] font-mono text-blue-100 font-normal mt-0.5">http://bit.ly/chase-unlock-992</span>
                            </span>
                        </div>
                        <p class="text-xs text-slate-400 pt-4 border-t border-slate-100 clickable-area px-2 py-1 -mx-2" data-safe="true">
                            Automated Security Notification &bull; Do not reply to this email.
                        </p>
                    </div>
                `
            },
            {
                id: 2,
                type: 'email',
                title: 'Fake Remote Student Internship',
                senderName: 'Elena Vance (HR Recruiting)',
                senderEmail: 'hr.hiring.globaltech2026@gmail.com',
                subject: 'Remote Student Assistant Position — Immediate Start!',
                timestamp: 'Yesterday, 4:42 PM',
                flags: {
                    's2-sender': {
                        category: 'Spoofed Senders',
                        title: 'Free Personal Email for Corporate Hiring',
                        explanation: 'Legitimate companies recruit from their official corporate domain (e.g., @company.com), not a free @gmail.com address.'
                    },
                    's2-pay': {
                        category: 'Financial Traps',
                        title: 'Too-Good-To-Be-True Pay & No Interview',
                        explanation: 'Offering $450/week for 5 hours of basic work with zero interview is a classic hook used to target college students.'
                    },
                    's2-check': {
                        category: 'Financial Traps',
                        title: 'Fake Check & Zelle Equipment Trap',
                        explanation: 'The "we will mail you a check to buy equipment via Zelle" script is a well-known fake check scam. The check bounces later, and your Zelle money is gone forever.'
                    }
                },
                renderHTML: () => `
                    <div class="bg-slate-50 border-b border-slate-200 px-5 py-3 flex items-center justify-between">
                        <div class="flex items-center gap-2">
                            <span class="w-3 h-3 rounded-full bg-red-400"></span>
                            <span class="w-3 h-3 rounded-full bg-amber-400"></span>
                            <span class="w-3 h-3 rounded-full bg-emerald-400"></span>
                            <span class="ml-2 text-xs font-semibold text-slate-500">Inbox — Career Opportunity</span>
                        </div>
                        <span class="text-xs text-slate-400">Yesterday, 4:42 PM</span>
                    </div>
                    <div class="p-5 sm:p-6 border-b border-slate-100 space-y-2">
                        <h3 class="text-lg font-bold text-navy clickable-area px-2 py-1 -mx-2" data-safe="true">
                            Remote Student Assistant Position — Immediate Start!
                        </h3>
                        <div class="flex flex-wrap items-center gap-2 text-sm">
                            <span class="text-slate-500">From:</span>
                            <span class="font-semibold text-slate-800">Elena Vance (HR Recruiting)</span>
                            <span class="clickable-area px-2 py-0.5 text-slate-600 font-mono text-xs bg-slate-100 rounded" data-flag-id="s2-sender">
                                &lt;hr.hiring.globaltech2026@gmail.com&gt;
                            </span>
                        </div>
                    </div>
                    <div class="p-5 sm:p-6 space-y-4 text-sm text-slate-700 leading-relaxed">
                        <p class="clickable-area px-2 py-1 -mx-2" data-safe="true">
                            Hello Student,
                        </p>
                        <p class="clickable-area px-2 py-1 -mx-2" data-flag-id="s2-pay">
                            We found your profile through your university directory and would like to offer you a flexible remote internship. <strong>Pay is $450/week for just 5 hours of simple data entry—no interview required!</strong>
                        </p>
                        <p class="clickable-area px-2 py-1 -mx-2" data-flag-id="s2-check">
                            To get started today, we will email you a mobile check for $1,850 to cover your home office laptop. <strong>Please deposit it and Zelle $1,400 to our approved equipment vendor</strong> so they can ship your gear overnight.
                        </p>
                        <p class="clickable-area px-2 py-1 -mx-2 text-slate-600" data-safe="true">
                            Reply with your full name and phone number to accept.
                        </p>
                    </div>
                `
            },
            {
                id: 3,
                type: 'sms',
                title: 'Fake USPS Delivery Smishing Text',
                flags: {
                    's3-number': {
                        category: 'Spoofed Senders',
                        title: 'Suspicious International / Random Number',
                        explanation: 'USPS uses official 5-digit short codes for tracking alerts—never a random international phone number (+44).'
                    },
                    's3-fee': {
                        category: 'Urgency Tactics',
                        title: 'Fake Redelivery Fee & Return Threat',
                        explanation: 'Creating panic about a held package with a small $3.00 fee is designed to get you to enter your credit card details without thinking.'
                    },
                    's3-link': {
                        category: 'Malicious Links',
                        title: 'Sketchy ".xyz" Domain Extension',
                        explanation: 'Official US Postal Service links always end in "usps.com". A ".xyz" domain is a cheap, disposable domain commonly used by scammers.'
                    }
                },
                renderHTML: () => `
                    <!-- Smartphone SMS UI -->
                    <div class="bg-slate-900 text-white px-5 py-3.5 flex items-center justify-between">
                        <div class="flex items-center gap-3">
                            <div class="w-8 h-8 rounded-full bg-slate-700 flex items-center justify-center text-xs font-bold">SMS</div>
                            <div>
                                <div class="clickable-area px-2 py-0.5 -mx-2 font-mono text-sm font-semibold text-white hover:bg-slate-800" data-flag-id="s3-number">
                                    +44 7911 842910
                                </div>
                                <div class="text-[11px] text-slate-400">Text Message &bull; Unknown Sender</div>
                            </div>
                        </div>
                        <span class="text-xs text-slate-400">11:08 AM</span>
                    </div>
                    <div class="p-6 sm:p-8 bg-slate-100 min-h-[280px] flex flex-col justify-center">
                        <div class="text-center text-xs text-slate-400 mb-4 clickable-area inline-block mx-auto px-2" data-safe="true">
                            Today 11:08 AM
                        </div>
                        <!-- Incoming SMS Bubble -->
                        <div class="max-w-md bg-white border border-slate-200 rounded-2xl rounded-tl-sm p-4 shadow-sm space-y-2.5 text-sm text-slate-800 leading-relaxed">
                            <p class="font-semibold text-navy clickable-area px-1.5 py-0.5 -mx-1.5" data-safe="true">
                                [USPS Alert] Delivery Attempt Failed
                            </p>
                            <p class="clickable-area px-1.5 py-0.5 -mx-1.5" data-flag-id="s3-fee">
                                Your package cannot be delivered due to an incomplete street address. Confirm your details and pay a $3.00 redelivery fee within 12 hours or it will be returned to sender.
                            </p>
                            <p class="pt-1">
                                <span class="clickable-area inline-block px-2 py-1 -mx-2 text-brand underline font-mono text-xs break-all" data-flag-id="s3-link">
                                    https://usps-track-redelivery.xyz/confirm-address
                                </span>
                            </p>
                        </div>
                    </div>
                `
            },
            {
                id: 4,
                type: 'email',
                title: 'Fake Campus IT Password Expiration',
                flags: {
                    's4-sender': {
                        category: 'Spoofed Senders',
                        title: 'Typosquatting Domain ("universtiy")',
                        explanation: 'Look closely at the spelling: "universtiy-portal.org" swaps the "i" and "t" to trick readers skimming the sender address.'
                    },
                    's4-urgency': {
                        category: 'Urgency Tactics',
                        title: 'Extreme 2-Hour Lockout Threat',
                        explanation: 'Threatening to delete your emails and lock you out of classes in 2 hours is a classic fear tactic to force an immediate click.'
                    },
                    's4-link': {
                        category: 'Malicious Links',
                        title: 'External Unofficial Login Page',
                        explanation: 'The button leads to "login-sso-update.net" instead of your official university ".edu" single sign-on portal.'
                    }
                },
                renderHTML: () => `
                    <div class="bg-slate-50 border-b border-slate-200 px-5 py-3 flex items-center justify-between">
                        <div class="flex items-center gap-2">
                            <span class="w-3 h-3 rounded-full bg-red-400"></span>
                            <span class="w-3 h-3 rounded-full bg-amber-400"></span>
                            <span class="w-3 h-3 rounded-full bg-emerald-400"></span>
                            <span class="ml-2 text-xs font-semibold text-slate-500">Inbox — IT Helpdesk</span>
                        </div>
                        <span class="text-xs text-slate-400">Today, 1:20 PM</span>
                    </div>
                    <div class="p-5 sm:p-6 border-b border-slate-100 space-y-2">
                        <h3 class="text-lg font-bold text-navy clickable-area px-2 py-1 -mx-2" data-safe="true">
                            FINAL NOTICE: Campus Account Password Expiring
                        </h3>
                        <div class="flex flex-wrap items-center gap-2 text-sm">
                            <span class="text-slate-500">From:</span>
                            <span class="font-semibold text-slate-800">IT Support Desk</span>
                            <span class="clickable-area px-2 py-0.5 text-slate-600 font-mono text-xs bg-slate-100 rounded" data-flag-id="s4-sender">
                                &lt;helpdesk@universtiy-portal.org&gt;
                            </span>
                        </div>
                    </div>
                    <div class="p-5 sm:p-6 space-y-4 text-sm text-slate-700 leading-relaxed">
                        <p class="clickable-area px-2 py-1 -mx-2" data-safe="true">
                            Dear Student / Faculty Member,
                        </p>
                        <p class="clickable-area px-2 py-1 -mx-2" data-flag-id="s4-urgency">
                            Your campus email and Canvas password is set to expire in <strong>2 hours</strong>. Failure to keep your current password will result in immediate account deactivation and loss of stored files.
                        </p>
                        <div class="pt-2">
                            <span class="clickable-area inline-block px-5 py-3 bg-navy text-white font-semibold rounded-xl shadow-sm" data-flag-id="s4-link">
                                Keep Current Password &rarr; <span class="block text-[11px] font-mono text-slate-300 font-normal mt-0.5">https://login-sso-update.net/auth</span>
                            </span>
                        </div>
                        <p class="text-xs text-slate-400 pt-4 border-t border-slate-100 clickable-area px-2 py-1 -mx-2" data-safe="true">
                            Information Technology Services &bull; Ticket #IT-48291
                        </p>
                    </div>
                `
            }
        ];

        // ==========================================
        // SIMULATOR STATE
        // ==========================================
        let currentScenarioIdx = 0;
        let score = 0;
        let totalClicks = 0;
        let correctClicks = 0;
        let foundFlagsInCurrent = new Set();
        let allFoundFlags = new Set(); // tracks across all scenarios
        let revealedInCurrent = false;

        // DOM Elements
        const messageContainer = document.getElementById('message-container');
        const explanationsList = document.getElementById('explanations-list');
        const feedbackBanner = document.getElementById('feedback-banner');
        const feedbackBannerText = document.getElementById('feedback-banner-text');
        const scenarioNumEl = document.getElementById('scenario-num');
        const scenarioTotalEl = document.getElementById('scenario-total');
        const flagsFoundCountEl = document.getElementById('flags-found-count');
        const flagsTotalCountEl = document.getElementById('flags-total-count');
        const liveScoreEl = document.getElementById('live-score');
        const panelBadgeEl = document.getElementById('panel-badge');
        const progressBarEl = document.getElementById('sim-progress-bar');
        const btnNextText = document.getElementById('btn-next-text');

        /**
         * Renders the current scenario into the workspace
         */
        function loadScenario(index) {
            const scenario = SCENARIOS[index];
            foundFlagsInCurrent.clear();
            revealedInCurrent = false;

            // Update Header Stats
            scenarioNumEl.textContent = index + 1;
            scenarioTotalEl.textContent = SCENARIOS.length;
            const totalFlags = Object.keys(scenario.flags).length;
            flagsFoundCountEl.textContent = 0;
            flagsTotalCountEl.textContent = totalFlags;
            panelBadgeEl.textContent = `0 / ${totalFlags} Found`;
            progressBarEl.style.width = `${((index + 1) / SCENARIOS.length) * 100}%`;
            btnNextText.textContent = index === SCENARIOS.length - 1 ? 'View Results' : 'Next Scenario';

            // Reset Feedback Banner
            setBanner('info', `Scenario ${index + 1}: "${scenario.title}" — Click on any suspicious elements in the message.`);

            // Render Message HTML
            messageContainer.innerHTML = scenario.renderHTML();
            messageContainer.classList.remove('fade-in');
            void messageContainer.offsetWidth; // trigger reflow
            messageContainer.classList.add('fade-in');

            // Reset Explanations List
            explanationsList.innerHTML = `
                <div class="text-center py-8 px-4 text-slate-400 text-sm border-2 border-dashed border-slate-200 rounded-xl">
                    No red flags spotted yet in this scenario. Inspect the sender address, tone, and links carefully!
                </div>
            `;

            // Attach click listeners to interactive areas
            attachMessageListeners(scenario);
        }

        /**
         * Attaches click handlers to both red-flag elements and safe elements
         */
        function attachMessageListeners(scenario) {
            const flagEls = messageContainer.querySelectorAll('[data-flag-id]');
            const safeEls = messageContainer.querySelectorAll('[data-safe="true"]');

            flagEls.forEach(el => {
                el.addEventListener('click', (e) => {
                    e.stopPropagation();
                    const flagId = el.getAttribute('data-flag-id');
                    handleFlagClick(el, flagId, scenario);
                });
            });

            safeEls.forEach(el => {
                el.addEventListener('click', (e) => {
                    e.stopPropagation();
                    totalClicks++;
                    el.classList.remove('safe-click-feedback');
                    void el.offsetWidth;
                    el.classList.add('safe-click-feedback');
                    setBanner('neutral', 'Nothing suspicious here—look closer at the sender address, urgency, links, or payment requests.');
                });
            });
        }

        /**
         * Handles clicking a legitimate red flag
         */
        function handleFlagClick(el, flagId, scenario, isAutoReveal = false) {
            if (foundFlagsInCurrent.has(flagId)) return;

            foundFlagsInCurrent.add(flagId);
            if (!isAutoReveal) {
                allFoundFlags.add(flagId);
                totalClicks++;
                correctClicks++;
                score += 100;
                liveScoreEl.textContent = score;
            }

            // Visually highlight the element
            el.classList.add('flag-found');
            if (!el.querySelector('.flag-check-badge')) {
                const badge = document.createElement('span');
                badge.className = 'flag-check-badge inline-flex items-center ml-1.5 px-1.5 py-0.5 rounded text-[10px] font-bold bg-danger text-white align-middle';
                badge.textContent = '✓ RED FLAG';
                el.appendChild(badge);
            }

            const flagData = scenario.flags[flagId];
            addExplanationCard(flagData, isAutoReveal);

            // Update counters
            const totalFlags = Object.keys(scenario.flags).length;
            flagsFoundCountEl.textContent = foundFlagsInCurrent.size;
            panelBadgeEl.textContent = `${foundFlagsInCurrent.size} / ${totalFlags} Found`;

            if (foundFlagsInCurrent.size === totalFlags) {
                setBanner('success', `Great job! You found all ${totalFlags} red flags in this scenario. Click "${btnNextText.textContent}" to continue.`);
            } else if (!isAutoReveal) {
                setBanner('success', `Nice catch! You spotted "${flagData.title}" (+100 pts). Keep looking for the remaining flags.`);
            }
        }

        /**
         * Appends an educational explanation card to the right-hand panel
         */
        function addExplanationCard(flagData, isAutoReveal) {
            // Clear empty state if first card
            if (foundFlagsInCurrent.size === 1) {
                explanationsList.innerHTML = '';
            }

            const card = document.createElement('div');
            card.className = 'fade-in bg-white rounded-xl p-4 border border-red-200 shadow-sm';
            card.innerHTML = `
                <div class="flex items-center justify-between gap-2 mb-1.5">
                    <span class="text-[11px] font-bold uppercase tracking-wider px-2 py-0.5 rounded-full bg-red-50 text-danger">
                        ${flagData.category}
                    </span>
                    ${isAutoReveal ? '<span class="text-[11px] text-slate-400 font-medium">Revealed</span>' : '<span class="text-[11px] text-safe font-bold">+100 pts</span>'}
                </div>
                <h4 class="font-bold text-navy text-sm mb-1">${flagData.title}</h4>
                <p class="text-xs text-slate-600 leading-relaxed">${flagData.explanation}</p>
            `;
            explanationsList.prepend(card);
        }

        /**
         * Updates the top status/hint banner in the right panel
         */
        function setBanner(type, message) {
            feedbackBanner.className = 'rounded-2xl p-4 border text-sm flex items-start gap-3 transition-colors ';
            if (type === 'success') {
                feedbackBanner.className += 'border-emerald-200 bg-emerald-50 text-emerald-900';
            } else if (type === 'hint') {
                feedbackBanner.className += 'border-amber-200 bg-amber-50 text-amber-900';
            } else if (type === 'neutral') {
                feedbackBanner.className += 'border-slate-200 bg-slate-100 text-slate-700';
            } else {
                feedbackBanner.className += 'border-blue-100 bg-blue-50/70 text-blue-900';
            }
            feedbackBannerText.textContent = message;
        }

        /**
         * Hint Button Handler
         */
        document.getElementById('btn-hint').addEventListener('click', () => {
            const scenario = SCENARIOS[currentScenarioIdx];
            const unfoundIds = Object.keys(scenario.flags).filter(id => !foundFlagsInCurrent.has(id));
            if (unfoundIds.length === 0) {
                setBanner('success', 'You have already found every red flag in this scenario!');
                return;
            }
            const nextFlag = scenario.flags[unfoundIds[0]];
            setBanner('hint', `Hint: Look closely for an example of "${nextFlag.category}" inside this message.`);
        });

        /**
         * Reveal All Button Handler
         */
        document.getElementById('btn-reveal').addEventListener('click', () => {
            const scenario = SCENARIOS[currentScenarioIdx];
            Object.keys(scenario.flags).forEach(flagId => {
                if (!foundFlagsInCurrent.has(flagId)) {
                    const el = messageContainer.querySelector(`[data-flag-id="${flagId}"]`);
                    if (el) handleFlagClick(el, flagId, scenario, true);
                }
            });
            setBanner('info', 'All remaining red flags have been revealed for review.');
        });

        /**
         * Next Scenario / Finish Button Handler
         */
        document.getElementById('btn-next').addEventListener('click', () => {
            if (currentScenarioIdx < SCENARIOS.length - 1) {
                currentScenarioIdx++;
                loadScenario(currentScenarioIdx);
            } else {
                showResultsDashboard();
            }
        });

        /**
         * Displays the End-of-Simulation Results Dashboard
         */
        function showResultsDashboard() {
            document.getElementById('simulator-workspace').classList.add('hidden');
            document.getElementById('sim-stats-bar').classList.add('hidden');
            document.getElementById('sim-progress-container').classList.add('hidden');
            document.getElementById('results-dashboard').classList.remove('hidden');

            // Calculate totals
            let totalPossibleFlags = 0;
            const categoryStats = {
                'Spoofed Senders': { found: 0, total: 0 },
                'Urgency Tactics': { found: 0, total: 0 },
                'Malicious Links': { found: 0, total: 0 },
                'Financial Traps': { found: 0, total: 0 }
            };

            SCENARIOS.forEach(s => {
                Object.entries(s.flags).forEach(([id, flag]) => {
                    totalPossibleFlags++;
                    if (categoryStats[flag.category]) {
                        categoryStats[flag.category].total++;
                        if (allFoundFlags.has(id)) {
                            categoryStats[flag.category].found++;
                        }
                    }
                });
            });

            const accuracy = totalClicks > 0 ? Math.round((correctClicks / totalClicks) * 100) : 0;
            const completionRatio = allFoundFlags.size / totalPossibleFlags;

            // Determine Readiness Rank
            const rankBadge = document.getElementById('rank-badge');
            const rankSummary = document.getElementById('rank-summary');
            if (completionRatio >= 0.85 && accuracy >= 70) {
                rankBadge.textContent = '🏆 Readiness Rank: Scam-Proof Pro';
                rankBadge.className = 'inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-emerald-100 text-emerald-800 text-sm font-bold mb-4';
                rankSummary.textContent = 'Outstanding! You consistently spotted spoofed domains, urgency traps, and malicious links with high precision.';
            } else if (completionRatio >= 0.5) {
                rankBadge.textContent = '🛡️ Readiness Rank: Alert Defender';
                rankBadge.className = 'inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-blue-100 text-blue-800 text-sm font-bold mb-4';
                rankSummary.textContent = 'Solid awareness! You caught most major red flags. Review the categories below to sharpen your instincts even further.';
            } else {
                rankBadge.textContent = '⚠️ Readiness Rank: Needs Practice';
                rankBadge.className = 'inline-flex items-center gap-2 px-4 py-1.5 rounded-full bg-amber-100 text-amber-800 text-sm font-bold mb-4';
                rankSummary.textContent = 'Scammers are tricky! Use the 5-Second Checklist below and retake the simulation to build your pattern recognition.';
            }

            // Populate Metrics
            document.getElementById('final-score-val').textContent = `${score} pts`;
            document.getElementById('final-flags-val').textContent = `${allFoundFlags.size} / ${totalPossibleFlags}`;
            document.getElementById('final-accuracy-val').textContent = `${accuracy}%`;

            // Populate Category Breakdown
            const breakdownEl = document.getElementById('category-breakdown');
            breakdownEl.innerHTML = Object.entries(categoryStats).map(([cat, data]) => {
                const pct = data.total > 0 ? Math.round((data.found / data.total) * 100) : 0;
                return `
                    <div class="p-4 rounded-xl bg-slate-50 border border-slate-200">
                        <div class="flex justify-between items-center text-sm font-semibold text-navy mb-2">
                            <span>${cat}</span>
                            <span class="text-xs text-slate-500">${data.found} / ${data.total} spotted</span>
                        </div>
                        <div class="w-full h-2 bg-slate-200 rounded-full overflow-hidden">
                            <div class="h-full ${pct >= 75 ? 'bg-safe' : pct >= 50 ? 'bg-brand' : 'bg-amber-500'} rounded-full" style="width: ${pct}%"></div>
                        </div>
                    </div>
                `;
            }).join('');
        }

        /**
         * Retake Training Handler
         */
        document.getElementById('btn-retake').addEventListener('click', () => {
            currentScenarioIdx = 0;
            score = 0;
            totalClicks = 0;
            correctClicks = 0;
            allFoundFlags.clear();
            liveScoreEl.textContent = '0';

            document.getElementById('results-dashboard').classList.add('hidden');
            document.getElementById('simulator-workspace').classList.remove('hidden');
            document.getElementById('sim-stats-bar').classList.remove('hidden');
            document.getElementById('sim-progress-container').classList.remove('hidden');
            loadScenario(0);
        });

        // ==========================================
        // CHECKLIST ACCORDION LOGIC
        // ==========================================
        function toggleChecklistCard(cardEl) {
            const detail = cardEl.querySelector('.checklist-detail');
            const chevron = cardEl.querySelector('.chevron-icon');
            detail.classList.toggle('hidden');
            chevron.classList.toggle('rotate-180');
        }

        // ==========================================
        // SUSPICIOUS LINK ANALYZER LOGIC
        // ==========================================
        const urlInput = document.getElementById('url-input');
        const urlResultBox = document.getElementById('url-analysis-result');

        function analyzeUrl(rawInput) {
            let input = rawInput.trim();
            if (!input) return;

            // Prepend https:// if user omitted protocol
            if (!/^https?:\/\//i.test(input)) {
                input = 'https://' + input;
            }

            try {
                const parsed = new URL(input);
                const hostname = parsed.hostname.toLowerCase();
                const parts = hostname.split('.');

                // Basic root domain extraction (last 2 labels)
                const rootDomain = parts.length >= 2 ? parts.slice(-2).join('.') : hostname;
                const subdomain = parts.length > 2 ? parts.slice(0, -2).join('.') : '(none)';
                const tld = parts[parts.length - 1];

                // Heuristic Risk Evaluation
                const suspiciousTlds = ['ru', 'xyz', 'top', 'tk', 'cn', 'zip', 'click'];
                const knownBrands = ['paypal', 'chase', 'apple', 'microsoft', 'amazon', 'usps', 'google', 'netflix'];
                
                const brandInSubdomain = knownBrands.some(b => subdomain.includes(b) && !rootDomain.includes(b));
                const isSuspiciousTld = suspiciousTlds.includes(tld);
                const isInsecureHttp = parsed.protocol === 'http:';
                const hasHyphenatedBrand = knownBrands.some(b => rootDomain.includes(b + '-') || rootDomain.includes('-' + b));

                const verdictBadge = document.getElementById('url-verdict-badge');
                const explanationEl = document.getElementById('url-explanation');

                if (brandInSubdomain || isSuspiciousTld || hasHyphenatedBrand) {
                    verdictBadge.textContent = '🚨 High Risk — Likely Phishing';
                    verdictBadge.className = 'inline-block mt-1 px-3 py-1 rounded-full text-xs font-bold bg-red-500/20 text-red-300 border border-red-500/40';
                    
                    let reasons = [];
                    if (brandInSubdomain) reasons.push(`It puts a trusted brand name inside the subdomain ("${subdomain}") to disguise the real owner ("${rootDomain}").`);
                    if (hasHyphenatedBrand) reasons.push(`It uses a hyphenated lookalike domain ("${rootDomain}") instead of the official brand domain.`);
                    if (isSuspiciousTld) reasons.push(`The ".${tld}" top-level domain is frequently abused in phishing campaigns.`);
                    if (isInsecureHttp) reasons.push('It uses unencrypted "http://" instead of "https://".');
                    explanationEl.textContent = reasons.join(' ');
                } else if (isInsecureHttp) {
                    verdictBadge.textContent = '⚠️ Caution — Unencrypted HTTP';
                    verdictBadge.className = 'inline-block mt-1 px-3 py-1 rounded-full text-xs font-bold bg-amber-500/20 text-amber-300 border border-amber-500/40';
                    explanationEl.textContent = `The root domain is "${rootDomain}", which looks structurally normal, but it uses unencrypted "http://". Never enter passwords on non-HTTPS pages.`;
                } else {
                    verdictBadge.textContent = '✅ Looks Structurally Clean';
                    verdictBadge.className = 'inline-block mt-1 px-3 py-1 rounded-full text-xs font-bold bg-emerald-500/20 text-emerald-300 border border-emerald-500/40';
                    explanationEl.textContent = `This link goes directly to the root domain "${rootDomain}" over encrypted HTTPS with no deceptive subdomain tricks. Still verify you recognize "${rootDomain}" before logging in.`;
                }

                document.getElementById('url-root-domain').textContent = rootDomain;
                document.getElementById('url-part-protocol').textContent = parsed.protocol.replace(':', '');
                document.getElementById('url-part-subdomain').textContent = subdomain;
                document.getElementById('url-part-path').textContent = parsed.pathname + parsed.search;

                urlResultBox.classList.remove('hidden');
            } catch (err) {
                const verdictBadge = document.getElementById('url-verdict-badge');
                verdictBadge.textContent = 'Invalid URL Format';
                verdictBadge.className = 'inline-block mt-1 px-3 py-1 rounded-full text-xs font-bold bg-slate-700 text-slate-300';
                document.getElementById('url-root-domain').textContent = '—';
                document.getElementById('url-part-protocol').textContent = '—';
                document.getElementById('url-part-subdomain').textContent = '—';
                document.getElementById('url-part-path').textContent = '—';
                document.getElementById('url-explanation').textContent = 'Please enter a valid web address (for example: https://paypal.com.account-verify.ru/login).';
                urlResultBox.classList.remove('hidden');
            }
        }

        document.getElementById('btn-analyze-url').addEventListener('click', () => {
            analyzeUrl(urlInput.value);
        });

        urlInput.addEventListener('keydown', (e) => {
            if (e.key === 'Enter') analyzeUrl(urlInput.value);
        });

        document.querySelectorAll('.sample-url-btn').forEach(btn => {
            btn.addEventListener('click', () => {
                const sample = btn.getAttribute('data-url');
                urlInput.value = sample;
                analyzeUrl(sample);
            });
        });

        // Initialize Simulator on Page Load
        window.addEventListener('DOMContentLoaded', () => {
            loadScenario(0);
        });
    </script>
</body>
</html>
