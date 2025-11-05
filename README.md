<!DOCTYPE html>
<html lang="ru">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>МедКонсалт - Онлайн медицинские консультации</title>
    <style>
        :root {
            --primary: #1a73e8;
            --primary-dark: #0d47a1;
            --secondary: #34a853;
            --danger: #ea4335;
            --warning: #f9ab00;
            --light: #f8f9fa;
            --dark: #202124;
            --gray: #5f6368;
            --border: #dadce0;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Roboto, Oxygen, Ubuntu, sans-serif;
        }
        
        body {
            background-color: #f5f7fa;
            color: var(--dark);
            line-height: 1.6;
        }
        
        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        
        /* Header Styles */
        header {
            background: white;
            box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
            position: sticky;
            top: 0;
            z-index: 100;
        }
        
        .header-content {
            display: flex;
            justify-content: space-between;
            align-items: center;
            padding: 15px 0;
        }
        
        .logo {
            display: flex;
            align-items: center;
        }
        
        .logo h1 {
            font-size: 24px;
            margin-left: 10px;
            color: var(--primary);
        }
        
        .logo-icon {
            font-size: 28px;
            color: var(--primary);
        }
        
        nav ul {
            display: flex;
            list-style: none;
        }
        
        nav ul li {
            margin-left: 20px;
        }
        
        nav ul li a {
            color: var(--gray);
            text-decoration: none;
            font-weight: 500;
            padding: 8px 15px;
            border-radius: 20px;
            transition: all 0.3s;
        }
        
        nav ul li a:hover, nav ul li a.active {
            background-color: var(--primary);
            color: white;
        }
        
        /* Main Content Styles */
        .main-content {
            padding: 40px 0;
            min-height: calc(100vh - 180px);
        }
        
        .page {
            display: none;
            background: white;
            border-radius: 10px;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.05);
            padding: 30px;
            margin-bottom: 30px;
        }
        
        .page.active {
            display: block;
            animation: fadeIn 0.5s;
        }
        
        @keyframes fadeIn {
            from { opacity: 0; }
            to { opacity: 1; }
        }
        
        h2 {
            color: var(--primary-dark);
            margin-bottom: 20px;
            padding-bottom: 10px;
            border-bottom: 2px solid var(--border);
        }
        
        /* Home Page Styles */
        .hero {
            text-align: center;
            padding: 40px 0;
            background: linear-gradient(135deg, #e3f2fd, #f5f7fa);
            border-radius: 10px;
            margin-bottom: 40px;
        }
        
        .hero h1 {
            font-size: 2.5rem;
            color: var(--primary-dark);
            margin-bottom: 15px;
        }
        
        .hero p {
            font-size: 1.2rem;
            color: var(--gray);
            max-width: 700px;
            margin: 0 auto 25px;
        }
        
        .stats {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin: 40px 0;
        }
        
        .stat-card {
            background: white;
            padding: 25px;
            border-radius: 10px;
            text-align: center;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
            border-left: 4px solid var(--primary);
        }
        
        .stat-card h3 {
            font-size: 2rem;
            color: var(--primary);
            margin-bottom: 10px;
        }
        
        .stat-card p {
            color: var(--gray);
            font-weight: 500;
        }
        
        .features {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 25px;
            margin-top: 40px;
        }
        
        .feature-card {
            background: white;
            padding: 25px;
            border-radius: 10px;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
            transition: transform 0.3s;
        }
        
        .feature-card:hover {
            transform: translateY(-5px);
        }
        
        .feature-card h3 {
            color: var(--primary-dark);
            margin-bottom: 15px;
            display: flex;
            align-items: center;
        }
        
        .feature-icon {
            margin-right: 10px;
            font-size: 1.5rem;
        }
        
        /* Form Styles */
        .form-container {
            max-width: 500px;
            margin: 0 auto;
        }
        
        .form-group {
            margin-bottom: 20px;
        }
        
        label {
            display: block;
            margin-bottom: 8px;
            font-weight: 500;
            color: var(--dark);
        }
        
        input, select, textarea {
            width: 100%;
            padding: 12px 15px;
            border: 1px solid var(--border);
            border-radius: 6px;
            font-size: 16px;
            transition: border 0.3s;
        }
        
        input:focus, select:focus, textarea:focus {
            border-color: var(--primary);
            outline: none;
            box-shadow: 0 0 0 2px rgba(26, 115, 232, 0.2);
        }
        
        button {
            background: var(--primary);
            color: white;
            border: none;
            padding: 12px 25px;
            border-radius: 6px;
            cursor: pointer;
            font-size: 16px;
            font-weight: 500;
            transition: background 0.3s;
        }
        
        button:hover {
            background: var(--primary-dark);
        }
        
        .btn-secondary {
            background: var(--secondary);
        }
        
        .btn-secondary:hover {
            background: #2d9249;
        }
        
        .btn-danger {
            background: var(--danger);
        }
        
        .btn-danger:hover {
            background: #d33426;
        }
        
        /* Admin Panel Styles */
        .admin-nav {
            display: flex;
            margin-bottom: 20px;
            border-bottom: 1px solid var(--border);
            flex-wrap: wrap;
        }
        
        .admin-nav button {
            background: none;
            color: var(--gray);
            border: none;
            padding: 12px 20px;
            margin-right: 5px;
            border-radius: 6px 6px 0 0;
            transition: all 0.3s;
        }
        
        .admin-nav button.active {
            background: var(--primary);
            color: white;
        }
        
        .admin-section {
            display: none;
        }
        
        .admin-section.active {
            display: block;
            animation: fadeIn 0.5s;
        }
        
        .metrics {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            margin-bottom: 30px;
        }
        
        .metric-card {
            background: white;
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
            text-align: center;
        }
        
        .metric-value {
            font-size: 2rem;
            font-weight: bold;
            margin: 10px 0;
        }
        
        .metric-good {
            color: var(--secondary);
        }
        
        .metric-warning {
            color: var(--warning);
        }
        
        .metric-danger {
            color: var(--danger);
        }
        
        .data-table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.05);
            border-radius: 8px;
            overflow: hidden;
        }
        
        .data-table th, .data-table td {
            padding: 12px 15px;
            text-align: left;
            border-bottom: 1px solid var(--border);
        }
        
        .data-table th {
            background-color: #f1f3f4;
            font-weight: 600;
            color: var(--dark);
        }
        
        .data-table tr:hover {
            background-color: #f8f9fa;
        }
        
        .action-buttons {
            display: flex;
            gap: 5px;
        }
        
        .action-btn {
            padding: 6px 12px;
            font-size: 14px;
        }
        
        /* Footer Styles */
        footer {
            background-color: var(--dark);
            color: white;
            padding: 30px 0;
            text-align: center;
        }
        
        .footer-content {
            display: flex;
            flex-direction: column;
            align-items: center;
        }
        
        .footer-links {
            display: flex;
            margin: 20px 0;
        }
        
        .footer-links a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
        }
        
        .footer-links a:hover {
            text-decoration: underline;
        }
        
        /* Responsive Styles */
        @media (max-width: 768px) {
            .header-content {
                flex-direction: column;
                text-align: center;
            }
            
            nav ul {
                margin-top: 15px;
                justify-content: center;
                flex-wrap: wrap;
            }
            
            nav ul li {
                margin: 5px;
            }
            
            .hero h1 {
                font-size: 2rem;
            }
            
            .admin-nav {
                justify-content: center;
            }
            
            .data-table {
                display: block;
                overflow-x: auto;
            }
        }
    </style>
</head>
<body>
    <header>
        <div class="container">
            <div class="header-content">
                <div class="logo">
                    <span class="logo-icon">⚕️</span>
                    <h1>МедКонсалт</h1>
                </div>
                <nav>
                    <ul>
                        <li><a href="#" class="active" onclick="showPage('home')">Главная</a></li>
                        <li><a href="#" onclick="showPage('login')">Вход</a></li>
                        <li><a href="#" onclick="showPage('register')">Регистрация</a></li>
                        <li><a href="#" onclick="showPage('admin')">Админ-панель</a></li>
                    </ul>
                </nav>
            </div>
        </div>
    </header>

    <div class="main-content">
        <div class="container">
            <!-- Главная страница -->
            <div id="home" class="page active">
                <div class="hero">
                    <h1>Онлайн-консультации с врачами 24/7</h1>
                    <p>Получите квалифицированную медицинскую помощь не выходя из дома. Наши специалисты готовы помочь в любое время.</p>
                    <button class="btn-secondary">Начать консультацию</button>
                </div>
                
                <div class="stats">
                    <div class="stat-card">
                        <h3>15,247</h3>
                        <p>Проведенных консультаций</p>
                    </div>
                    <div class="stat-card">
                        <h3>94%</h3>
                        <p>Довольных пациентов</p>
                    </div>
                    <div class="stat-card">
                        <h3>4.8/5</h3>
                        <p>Средняя оценка врачей</p>
                    </div>
                    <div class="stat-card">
                        <h3>5 мин</h3>
                        <p>Среднее время ответа</p>
                    </div>
                </div>
                
                <h2>Почему выбирают нас?</h2>
                <div class="features">
                    <div class="feature-card">
                        <h3><span class="feature-icon">⏱️</span> Быстрая помощь</h3>
                        <p>Среднее время ответа специалиста составляет менее 5 минут. Не нужно ждать записи к врачу.</p>
                    </div>
                    <div class="feature-card">
                        <h3><span class="feature-icon">👨‍⚕️</span> Квалифицированные врачи</h3>
                        <p>Все наши специалисты имеют сертификаты и многолетний опыт работы в медицине.</p>
                    </div>
                    <div class="feature-card">
                        <h3><span class="feature-icon">💰</span> Доступные цены</h3>
                        <p>Консультации в 2-3 раза дешевле очного приема без потери качества обслуживания.</p>
                    </div>
                </div>
            </div>

            <!-- Страница авторизации -->
            <div id="login" class="page">
                <div class="form-container">
                    <h2>Вход в систему</h2>
                    <form id="loginForm">
                        <div class="form-group">
                            <label for="loginEmail">Email</label>
                            <input type="email" id="loginEmail" placeholder="Введите ваш email" required>
                        </div>
                        <div class="form-group">
                            <label for="loginPassword">Пароль</label>
                            <input type="password" id="loginPassword" placeholder="Введите ваш пароль" required>
                        </div>
                        <button type="submit" class="btn-secondary" style="width: 100%;">Войти</button>
                    </form>
                    <p style="margin-top: 20px; text-align: center;">
                        Нет аккаунта? <a href="#" onclick="showPage('register')">Зарегистрируйтесь</a>
                    </p>
                </div>
            </div>

            <!-- Страница регистрации -->
            <div id="register" class="page">
                <div class="form-container">
                    <h2>Регистрация</h2>
                    <form id="registerForm">
                        <div class="form-group">
                            <label for="regName">ФИО</label>
                            <input type="text" id="regName" placeholder="Введите ваше полное имя" required>
                        </div>
                        <div class="form-group">
                            <label for="regEmail">Email</label>
                            <input type="email" id="regEmail" placeholder="Введите ваш email" required>
                        </div>
                        <div class="form-group">
                            <label for="regPhone">Телефон</label>
                            <input type="tel" id="regPhone" placeholder="Введите ваш телефон" required>
                        </div>
                        <div class="form-group">
                            <label for="regPassword">Пароль</label>
                            <input type="password" id="regPassword" placeholder="Придумайте пароль" required>
                        </div>
                        <div class="form-group">
                            <label for="regConfirmPassword">Подтверждение пароля</label>
                            <input type="password" id="regConfirmPassword" placeholder="Повторите пароль" required>
                        </div>
                        <button type="submit" style="width: 100%;">Зарегистрироваться</button>
                    </form>
                    <p style="margin-top: 20px; text-align: center;">
                        Уже есть аккаунт? <a href="#" onclick="showPage('login')">Войдите</a>
                    </p>
                </div>
            </div>

            <!-- Административный интерфейс -->
            <div id="admin" class="page">
                <h2>Панель администратора</h2>
                
                <div class="admin-nav">
                    <button class="active" onclick="showAdminSection('metrics')">Метрики</button>
                    <button onclick="showAdminSection('consultations')">Консультации</button>
                    <button onclick="showAdminSection('doctors')">Врачи</button>
                    <button onclick="showAdminSection('users')">Пользователи</button>
                    <button onclick="showAdminSection('reports')">Отчеты</button>
                </div>
                
                <!-- Метрики качества -->
                <div id="metrics" class="admin-section active">
                    <h3>Ключевые показатели качества</h3>
                    
                    <div class="metrics">
                        <div class="metric-card">
                            <h4>Количество обращений</h4>
                            <div class="metric-value">342</div>
                            <p>за последние 7 дней</p>
                        </div>
                        <div class="metric-card">
                            <h4>Среднее время ответа</h4>
                            <div class="metric-value metric-good">4.2 мин</div>
                            <p>Целевой показатель: ≤ 5 мин</p>
                        </div>
                        <div class="metric-card">
                            <h4>Удовлетворенность</h4>
                            <div class="metric-value metric-warning">87%</div>
                            <p>Целевой показатель: ≥ 90%</p>
                        </div>
                        <div class="metric-card">
                            <h4>Повторные обращения</h4>
                            <div class="metric-value metric-good">12%</div>
                            <p>Целевой показатель: ≤ 15%</p>
                        </div>
                    </div>
                    
                    <h3>Анализ качества ответов</h3>
                    <table class="data-table">
                        <thead>
                            <tr>
                                <th>Показатель</th>
                                <th>Значение</th>
                                <th>Статус</th>
                                <th>Тренд</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td>Полнота ответов</td>
                                <td>92%</td>
                                <td><span style="color: var(--secondary);">Хорошо</span></td>
                                <td>↑ 2%</td>
                            </tr>
                            <tr>
                                <td>Точность диагнозов</td>
                                <td>89%</td>
                                <td><span style="color: var(--warning);">Норма</span></td>
                                <td>→ 0%</td>
                            </tr>
                            <tr>
                                <td>Соблюдение протоколов</td>
                                <td>95%</td>
                                <td><span style="color: var(--secondary);">Хорошо</span></td>
                                <td>↑ 3%</td>
                            </tr>
                            <tr>
                                <td>Эмпатия в общении</td>
                                <td>84%</td>
                                <td><span style="color: var(--warning);">Норма</span></td>
                                <td>↓ 2%</td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                
                <!-- Управление консультациями -->
                <div id="consultations" class="admin-section">
                    <h3>Управление консультациями</h3>
                    <div style="display: flex; justify-content: space-between; margin-bottom: 20px;">
                        <button class="btn-secondary">Добавить консультацию</button>
                        <div>
                            <input type="text" placeholder="Поиск консультации..." style="width: 300px;">
                            <button>Найти</button>
                        </div>
                    </div>
                    <table class="data-table">
                        <thead>
                            <tr>
                                <th>ID</th>
                                <th>Пациент</th>
                                <th>Врач</th>
                                <th>Дата</th>
                                <th>Статус</th>
                                <th>Оценка</th>
                                <th>Действия</th>
                            </tr>
                        </thead>
                        <tbody>
                            <tr>
                                <td>#1254</td>
                                <td>Иванов А.С.</td>
                                <td>Петрова Е.В.</td>
                                <td>25.10.2023</td>
                                <td><span style="color: var(--secondary);">Завершена</span></td>
                                <td>5/5</td>
                                <td class="action-buttons">
                                    <button class="action-btn">Просмотр</button>
                                    <button class="action-btn btn-danger">Удалить</button>
                                </td>
                            </tr>
                            <tr>
                                <td>#1253</td>
                                <td>Сидорова М.К.</td>
                                <td>Козлов Д.И.</td>
                                <td>25.10.2023</td>
                                <td><span style="color: var(--warning);">В процессе</span></td>
                                <td>-</td>
                                <td class="action-buttons">
                                    <button class="action-btn">Просмотр</button>
                                    <button class="action-btn btn-danger">Удалить</button>
                                </td>
                            </tr>
                        </tbody>
                    </table>
                </div>
                
                <!-- Управление врачами -->
                <div id="doctors" class="admin-section">
                    <h3>Управление врачами</h3>
                    <p>Здесь будет интерфейс для управления данными врачей, их специализациями и расписанием.</p>
                </div>
                
                <!-- Управление пользователями -->
                <div id="users" class="admin-section">
                    <h3>Управление пользователями</h3>
                    <p>Здесь будет интерфейс для управления данными пациентов и их историей обращений.</p>
                </div>
                
                <!-- Отчеты -->
                <div id="reports" class="admin-section">
                    <h3>Отчеты и аналитика</h3>
                    <p>Здесь будут доступны различные отчеты по качеству услуг, загруженности врачей и статистике обращений.</p>
                </div>
            </div>
        </div>
    </div>

    <footer>
        <div class="container">
            <div class="footer-content">
                <div class="logo">
                    <span class="logo-icon">⚕️</span>
                    <h1>МедКонсалт</h1>
                </div>
                <div class="footer-links">
                    <a href="#">О нас</a>
                    <a href="#">Конфиденциальность</a>
                    <a href="#">Условия использования</a>
                    <a href="#">Контакты</a>
                </div>
                <p>© 2023 МедКонсалт. Все права защищены.</p>
            </div>
        </div>
    </footer>

    <script>
        // Функция для переключения между страницами
        function showPage(pageId) {
            // Скрыть все страницы
            document.querySelectorAll('.page').forEach(page => {
                page.classList.remove('active');
            });
            
            // Обновить активную ссылку в навигации
            document.querySelectorAll('nav a').forEach(link => {
                link.classList.remove('active');
            });
            event.target.classList.add('active');
            
            // Показать выбранную страницу
            document.getElementById(pageId).classList.add('active');
        }
        
        // Функция для переключения между разделами админ-панели
        function showAdminSection(sectionId) {
            // Скрыть все разделы
            document.querySelectorAll('.admin-section').forEach(section => {
                section.classList.remove('active');
            });
            
            // Убрать активный класс со всех кнопок
            document.querySelectorAll('.admin-nav button').forEach(button => {
                button.classList.remove('active');
            });
            
            // Показать выбранный раздел
            document.getElementById(sectionId).classList.add('active');
            
            // Добавить активный класс к нажатой кнопке
            event.target.classList.add('active');
        }
        
        // Обработчики форм
        document.getElementById('loginForm').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('Вход выполнен успешно!');
            showPage('home');
        });
        
        document.getElementById('registerForm').addEventListener('submit', function(e) {
            e.preventDefault();
            alert('Регистрация завершена успешно!');
            showPage('login');
        });
    </script>
</body>
</html>
