
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gurukul - Login</title>
    <!-- Google Fonts & FontAwesome Icons -->
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary-blue: #2563eb;
            --primary-hover: #1d4ed8;
            --bg-gradient-start: #e0f2fe;
            --bg-gradient-end: #fef08a;
            --text-dark: #1e293b;
            --text-muted: #64748b;
            --card-bg: #ffffff;
            --border-color: #cbd5e1;
            --input-focus: #3b82f6;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Poppins', sans-serif;
        }

        body {
            background: linear-gradient(135deg, var(--bg-gradient-start) 0%, #f0f9ff 50%, var(--bg-gradient-end) 100%);
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
            padding: 20px;
            overflow-x: hidden;
            position: relative;
        }

        /* Background Educational Doodles (Decorative Icons) */
        .bg-doodles {
            position: absolute;
            width: 100%;
            height: 100%;
            top: 0;
            left: 0;
            pointer-events: none;
            z-index: 1;
            opacity: 0.15;
        }

        .doodle {
            position: absolute;
            font-size: 24px;
            color: #0284c7;
        }
        .doodle-1 { top: 10%; left: 10%; }
        .doodle-2 { top: 15%; right: 12%; }
        .doodle-3 { top: 45%; left: 8%; }
        .doodle-4 { top: 50%; right: 7%; }
        .doodle-5 { bottom: 12%; left: 15%; }
        .doodle-6 { bottom: 10%; right: 10%; }

        /* Main Container */
        .login-container {
            width: 100%;
            max-width: 420px;
            background: transparent;
            z-index: 2;
            display: flex;
            flex-direction: column;
            align-items: center;
            animation: fadeIn 0.8s ease-out;
        }

        /* Logo & Illustration Section */
        .app-header {
            text-align: center;
            margin-bottom: 24px;
        }

        .illustration-box {
            position: relative;
            width: 150px;
            height: 150px;
            margin: 0 auto 12px;
        }

        .illustration-box svg {
            width: 100%;
            height: 100%;
        }

        .app-title {
            font-size: 28px;
            font-weight: 700;
            color: #0f172a;
            letter-spacing: 1px;
            margin-bottom: 4px;
            text-transform: uppercase;
        }

        .app-subtitle {
            font-size: 13px;
            color: var(--text-muted);
            font-weight: 500;
        }

        /* Form Card */
        .login-card {
            background: var(--card-bg);
            width: 100%;
            border-radius: 24px;
            padding: 32px 28px;
            box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.05), 0 8px 10px -6px rgba(0, 0, 0, 0.05);
            border: 1px solid rgba(255, 255, 255, 0.8);
        }

        .card-title {
            font-size: 22px;
            font-weight: 600;
            color: var(--text-dark);
            text-align: center;
            margin-bottom: 6px;
        }

        .card-desc {
            font-size: 13px;
            color: var(--text-muted);
            text-align: center;
            margin-bottom: 24px;
        }

        /* Input Group */
        .input-group {
            margin-bottom: 18px;
            text-align: left;
        }

        .input-label {
            display: block;
            font-size: 13px;
            font-weight: 600;
            color: var(--text-dark);
            margin-bottom: 6px;
        }

        .input-wrapper {
            position: relative;
            display: flex;
            align-items: center;
        }

        .input-icon {
            position: absolute;
            left: 14px;
            color: #94a3b8;
            font-size: 15px;
        }

        .input-field {
            width: 100%;
            padding: 12px 14px 12px 42px;
            border: 1.5px solid var(--border-color);
            border-radius: 12px;
            font-size: 14px;
            color: var(--text-dark);
            outline: none;
            transition: all 0.3s ease;
        }

        .input-field::placeholder {
            color: #94a3b8;
        }

        .input-field:focus {
            border-color: var(--input-focus);
            box-shadow: 0 0 0 4px rgba(59, 130, 246, 0.15);
        }

        .password-toggle {
            position: absolute;
            right: 14px;
            color: #94a3b8;
            cursor: pointer;
            font-size: 15px;
            transition: color 0.2s;
        }

        .password-toggle:hover {
            color: var(--text-dark);
        }

        /* Forgot Password */
        .forgot-pass-wrapper {
            display: flex;
            justify-content: flex-end;
            margin-top: -8px;
            margin-bottom: 22px;
        }

        .forgot-link {
            font-size: 12px;
            color: var(--primary-blue);
            text-decoration: none;
            font-weight: 500;
        }

        .forgot-link:hover {
            text-decoration: underline;
        }

        /* Primary Button */
        .btn-submit {
            width: 100%;
            background: var(--primary-blue);
            color: #ffffff;
            border: none;
            padding: 13px;
            border-radius: 12px;
            font-size: 15px;
            font-weight: 600;
            cursor: pointer;
            transition: all 0.2s ease;
            box-shadow: 0 4px 12px rgba(37, 99, 235, 0.25);
        }

        .btn-submit:hover {
            background: var(--primary-hover);
            transform: translateY(-1px);
            box-shadow: 0 6px 16px rgba(37, 99, 235, 0.35);
        }

        .btn-submit:active {
            transform: translateY(1px);
        }

        /* Divider */
        .divider {
            display: flex;
            align-items: center;
            text-align: center;
            margin: 20px 0;
            color: var(--text-muted);
            font-size: 12px;
        }

        .divider::before,
        .divider::after {
            content: '';
            flex: 1;
            border-bottom: 1px solid #e2e8f0;
        }

        .divider span {
            padding: 0 10px;
        }

        /* Social/Alternative Login */
        .social-login {
            display: flex;
            justify-content: center;
            gap: 16px;
            margin-bottom: 24px;
        }

        .social-btn {
            width: 44px;
            height: 44px;
            border-radius: 50%;
            border: 1px solid var(--border-color);
            background: #ffffff;
            display: flex;
            justify-content: center;
            align-items: center;
            cursor: pointer;
            transition: all 0.2s;
            box-shadow: 0 2px 4px rgba(0,0,0,0.02);
        }

        .social-btn:hover {
            background: #f8fafc;
            border-color: #94a3b8;
            transform: scale(1.05);
        }

        .social-btn i {
            font-size: 18px;
            color: #475569;
        }

        /* Footer Register Link */
        .signup-text {
            text-align: center;
            font-size: 13px;
            color: var(--text-muted);
        }

        .signup-text a {
            color: var(--primary-blue);
            text-decoration: none;
            font-weight: 600;
            margin-left: 4px;
        }

        .signup-text a:hover {
            text-decoration: underline;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Mobile Responsive */
        @media (max-width: 440px) {
            body {
                padding: 16px;
            }
            .login-card {
                padding: 24px 20px;
            }
            .illustration-box {
                width: 125px;
                height: 125px;
            }
        }
    </style>
</head>
<body>

    <!-- Background Doodles -->
    <div class="bg-doodles">
        <i class="fa-solid fa-calculator doodle doodle-1"></i>
        <i class="fa-solid fa-graduation-cap doodle doodle-2"></i>
        <i class="fa-solid fa-flask doodle doodle-3"></i>
        <i class="fa-solid fa-pencil doodle doodle-4"></i>
        <i class="fa-solid fa-book-open doodle doodle-5"></i>
        <i class="fa-solid fa-music doodle doodle-6"></i>
    </div>

    <div class="login-container">
        <!-- Header with Owl Illustration & Brand -->
        <header class="app-header">
            <div class="illustration-box">
                <svg viewBox="0 0 160 160" xmlns="http://www.w3.org/2000/svg">
                    <circle cx="80" cy="80" r="75" fill="none"/>
                    <!-- Stack of books -->
                    <rect x="50" y="115" width="60" height="12" rx="3" fill="#ef4444"/>
                    <rect x="45" y="125" width="70" height="12" rx="3" fill="#f59e0b"/>
                    <rect x="40" y="135" width="80" height="12" rx="3" fill="#3b82f6"/>
                    <rect x="53" y="118" width="54" height="2" fill="#fee2e2"/>
                    <rect x="48" y="128" width="64" height="2" fill="#fef3c7"/>
                    <rect x="43" y="138" width="74" height="2" fill="#dbeafe"/>
                    <!-- Telescope -->
                    <g transform="rotate(-25 35 105)">
                        <rect x="25" y="100" width="10" height="30" fill="#334155" rx="1"/>
                        <rect x="22" y="128" width="16" height="6" fill="#64748b" rx="1"/>
                        <line x1="30" y1="130" x2="20" y2="150" stroke="#1e293b" stroke-width="2"/>
                        <line x1="30" y1="130" x2="40" y2="150" stroke="#1e293b" stroke-width="2"/>
                    </g>
                    <!-- Pencil -->
                    <g transform="rotate(35 118 108)">
                        <polygon points="118,95 124,102 112,102" fill="#f59e0b"/>
                        <rect x="112" y="102" width="12" height="30" fill="#facc15" rx="1"/>
                        <rect x="112" y="126" width="12" height="6" fill="#f43f5e"/>
                    </g>
                    <!-- Light bulb & Sparkles -->
                    <g transform="translate(110, 20)">
                        <path d="M10,20 C10,13 18,13 18,20 C18,25 15,26 15,29 L13,29 C13,26 10,25 10,20 Z" fill="#fde047"/>
                        <rect x="13" y="29" width="3" height="3" fill="#94a3b8"/>
                        <circle cx="10" cy="12" r="1.5" fill="#facc15"/>
                    </g>
                    <path d="M40,32 L43,38 L37,36 Z" fill="#fbbf24"/>
                    <path d="M115,45 L118,51 L112,49 Z" fill="#fbbf24"/>
                    <!-- Cute Owl Body -->
                    <ellipse cx="80" cy="80" rx="35" ry="32" fill="#d97706"/>
                    <ellipse cx="80" cy="80" rx="31" ry="28" fill="#f59e0b"/>
                    <ellipse cx="80" cy="90" rx="22" ry="16" fill="#fef3c7"/>
                    <!-- Graduation Cap -->
                    <polygon points="80,34 110,43 80,52 50,43" fill="#1e293b"/>
                    <rect x="73" y="48" width="14" height="10" fill="#1e293b"/>
                    <line x1="95" y1="44" x2="105" y2="54" stroke="#fbbf24" stroke-width="2"/>
                    <circle cx="105" cy="54" r="3" fill="#fbbf24"/>
                    <!-- Eyes & Glasses -->
                    <circle cx="67" cy="71" r="14" fill="#ffffff" stroke="#1e293b" stroke-width="2"/>
                    <circle cx="93" cy="71" r="14" fill="#ffffff" stroke="#1e293b" stroke-width="2"/>
                    <line x1="77" y1="71" x2="83" y2="71" stroke="#1e293b" stroke-width="3"/>
                    <circle cx="68" cy="71" r="6" fill="#1e293b"/>
                    <circle cx="92" cy="71" r="6" fill="#1e293b"/>
                    <circle cx="66" cy="69" r="2" fill="#ffffff"/>
                    <circle cx="90" cy="69" r="2" fill="#ffffff"/>
                    <!-- Owl Beak -->
                    <polygon points="80,77 75,83 85,83" fill="#ea580c"/>
                    <!-- Wings -->
                    <path d="M47,75 Q32,82 45,95 Z" fill="#b45309"/>
                    <path d="M113,75 Q128,82 115,95 Z" fill="#b45309"/>
                    <!-- Feet -->
                    <ellipse cx="72" cy="112" rx="5" ry="3" fill="#ea580c"/>
                    <ellipse cx="88" cy="112" rx="5" ry="3" fill="#ea580c"/>
                </svg>
            </div>
            <h1 class="app-title">Gurukul</h1>
            <p class="app-subtitle">Your Learning Companion</p>
        </header>

        <!-- Login Form Card -->
        <main class="login-card">
            <h2 class="card-title">Welcome Back!</h2>
            <p class="card-desc">Sign in to continue your learning journey</p>

            <form id="loginForm" onsubmit="handleLogin(event)">
                <!-- Email / Student ID -->
                <div class="input-group">
                    <label class="input-label" for="studentId">Email / Student ID</label>
                    <div class="input-wrapper">
                        <i class="fa-regular fa-user input-icon"></i>
                        <input type="text" id="studentId" class="input-field" placeholder="Enter your email or student ID" required>
                    </div>
                </div>

                <!-- Password -->
                <div class="input-group">
                    <label class="input-label" for="password">Password</label>
                    <div class="input-wrapper">
                        <i class="fa-solid fa-lock input-icon"></i>
                        <input type="password" id="password" class="input-field" placeholder="••••••••" required>
                        <i class="fa-regular fa-eye password-toggle" id="togglePassword" onclick="togglePasswordVisibility()"></i>
                    </div>
                </div>

                <!-- Forgot Password link -->
                <div class="forgot-pass-wrapper">
                    <a href="#" class="forgot-link">Forgot Password?</a>
                </div>

                <!-- Sign In Button -->
                <button type="submit" class="btn-submit">Sign In</button>
            </form>

            <!-- Divider -->
            <div class="divider">
                <span>or sign in with</span>
            </div>

            <!-- Social Logins -->
            <div class="social-login">
                <button class="social-btn" title="Sign in with Google">
                    <svg width="20" height="20" viewBox="0 0 24 24">
                        <path fill="#4285F4" d="M22.56 12.25c0-.78-.07-1.53-.2-2.25H12v4.26h5.92c-.26 1.37-1.04 2.53-2.21 3.31v2.77h3.57c2.08-1.92 3.28-4.74 3.28-8.09z"/>
                        <path fill="#34A853" d="M12 23c2.97 0 5.46-.98 7.28-2.66l-3.57-2.77c-.98.66-2.23 1.06-3.71 1.06-2.86 0-5.29-1.93-6.16-4.53H2.18v2.84C3.99 20.53 7.7 23 12 23z"/>
                        <path fill="#FBBC05" d="M5.84 14.09c-.22-.66-.35-1.36-.35-2.09s.13-1.43.35-2.09V7.06H2.18C1.43 8.55 1 10.22 1 12s.43 3.45 1.18 4.94l3.66-2.85z"/>
                        <path fill="#EA4335" d="M12 5.38c1.62 0 3.06.56 4.21 1.64l3.15-3.15C17.45 2.09 14.97 1 12 1 7.7 1 3.99 3.47 2.18 7.06l3.66 2.85c.87-2.6 3.3-4.53 6.16-4.53z"/>
                    </svg>
                </button>
                <button class="social-btn" title="Sign in with Mobile OTP">
                    <i class="fa-solid fa-mobile-screen-button"></i>
                </button>
            </div>

            <!-- Sign Up Link -->
            <div class="signup-text">
                Don't have an account? <a href="/signup.html">Sign Up</a>
            </div>
        </main>
    </div>

    <!-- JavaScript connected to Backend -->
    <script>
        // Password Visibility Toggle
        function togglePasswordVisibility() {
            const passwordInput = document.getElementById('password');
            const toggleIcon = document.getElementById('togglePassword');
            
            if (passwordInput.type === 'password') {
                passwordInput.type = 'text';
                toggleIcon.classList.remove('fa-eye');
                toggleIcon.classList.add('fa-eye-slash');
            } else {
                passwordInput.type = 'password';
                toggleIcon.classList.remove('fa-eye-slash');
                toggleIcon.classList.add('fa-eye');
            }
        }

        // Form Submit Handler connected to /api/login
        async function handleLogin(event) {
            event.preventDefault();
            const studentId = document.getElementById('studentId').value;
            const password = document.getElementById('password').value;

            try {
                const response = await fetch('/api/login', {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json'
                    },
                    body: JSON.stringify({ studentId, password })
                });

                const data = await response.json();

                if (response.ok) {
                    localStorage.setItem('gurukul_token', data.token);
                    alert(`Welcome back, ${data.user.name}!`);
                } else {
                    alert(data.message || 'Login failed');
                }
            } catch (error) {
                console.error('Error:', error);
                alert('Server se connect nahi ho paya.');
            }
        }
    </script>
</body>
</html>
