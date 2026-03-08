# ai-content-generator
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>مولد أفكار المحتوى - Content Ideas Generator</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
        }

        .header {
            text-align: center;
            color: white;
            margin-bottom: 40px;
            animation: fadeInDown 0.6s ease;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 15px;
        }

        .header-icon {
            width: 50px;
            height: 50px;
            position: relative;
            display: inline-flex;
            align-items: center;
            justify-content: center;
        }

        .camera-icon {
            position: relative;
            width: 44px;
            height: 34px;
        }

        .camera-icon::before {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 44px;
            height: 28px;
            background: white;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.2);
        }

        .camera-icon::after {
            content: '';
            position: absolute;
            top: 0;
            left: 14px;
            width: 16px;
            height: 8px;
            background: white;
            border-radius: 4px 4px 0 0;
        }

        .camera-lens {
            position: absolute;
            bottom: 6px;
            left: 50%;
            transform: translateX(-50%);
            width: 14px;
            height: 14px;
            background: #667eea;
            border-radius: 50%;
            border: 2px solid white;
        }

        .header p {
            font-size: 1.2em;
            opacity: 0.9;
        }

        .main-content {
            display: grid;
            grid-template-columns: 1fr 1.5fr;
            gap: 30px;
            animation: fadeInUp 0.8s ease;
        }

        .generator-section {
            background: white;
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
        }

        .section-title {
            font-size: 1.5em;
            color: #667eea;
            margin-bottom: 20px;
            display: flex;
            align-items: center;
            gap: 15px;
        }

        .title-icon {
            width: 40px;
            height: 40px;
            position: relative;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .lightbulb-icon {
            position: relative;
            width: 24px;
            height: 32px;
        }

        .lightbulb-icon::before {
            content: '';
            position: absolute;
            top: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 20px;
            height: 20px;
            background: linear-gradient(135deg, #ffd32a 0%, #ffaa00 100%);
            border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%;
            box-shadow: 0 0 20px rgba(255, 211, 42, 0.5);
        }

        .lightbulb-icon::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 10px;
            height: 8px;
            background: #999;
            border-radius: 0 0 4px 4px;
        }

        .magic-wand-icon {
            position: relative;
            width: 28px;
            height: 28px;
        }

        .magic-wand-icon::before {
            content: '';
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%) rotate(45deg);
            width: 3px;
            height: 20px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            border-radius: 2px;
        }

        .magic-wand-icon::after {
            content: '';
            position: absolute;
            top: 3px;
            right: 3px;
            width: 8px;
            height: 8px;
            background: #ffd32a;
            clip-path: polygon(50% 0%, 61% 35%, 98% 35%, 68% 57%, 79% 91%, 50% 70%, 21% 91%, 32% 57%, 2% 35%, 39% 35%);
        }

        .star-particle {
            position: absolute;
            width: 4px;
            height: 4px;
            background: #667eea;
            clip-path: polygon(50% 0%, 61% 35%, 98% 35%, 68% 57%, 79% 91%, 50% 70%, 21% 91%, 32% 57%, 2% 35%, 39% 35%);
            animation: floatStar 2s ease-in-out infinite;
        }

        .star-particle:nth-child(1) { top: 0; left: 0; animation-delay: 0s; }
        .star-particle:nth-child(2) { top: 5px; right: 0; animation-delay: 0.4s; }
        .star-particle:nth-child(3) { bottom: 5px; left: 5px; animation-delay: 0.8s; }

        @keyframes floatStar {
            0%, 100% { opacity: 0.3; transform: scale(0.8); }
            50% { opacity: 1; transform: scale(1.2); }
        }

        .language-switcher {
            position: fixed;
            top: 20px;
            left: 20px;
            z-index: 1000;
            transition: all 0.3s ease;
        }

        .lang-btn {
            background: rgba(255, 255, 255, 0.95);
            border: 2px solid rgba(102, 126, 234, 0.3);
            border-radius: 50px;
            padding: 10px 20px;
            cursor: pointer;
            font-weight: 600;
            font-size: 0.95em;
            color: #667eea;
            display: flex;
            align-items: center;
            gap: 8px;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0, 0, 0, 0.1);
            backdrop-filter: blur(10px);
        }

        .lang-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(102, 126, 234, 0.3);
            border-color: #667eea;
        }

        .globe-icon {
            width: 20px;
            height: 20px;
            position: relative;
            display: inline-block;
        }

        .globe-icon::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 20px;
            height: 20px;
            border: 2px solid #667eea;
            border-radius: 50%;
        }

        .globe-icon::after {
            content: '';
            position: absolute;
            top: 0;
            left: 8px;
            width: 4px;
            height: 20px;
            border: 2px solid #667eea;
            border-radius: 50%;
            border-left: none;
            border-right: none;
        }

        .globe-line {
            position: absolute;
            top: 9px;
            left: 0;
            width: 20px;
            height: 2px;
            background: #667eea;
        }

        .input-group {
            margin-bottom: 20px;
        }

        .input-group label {
            display: block;
            margin-bottom: 8px;
            color: #333;
            font-weight: 600;
        }

        .input-group select,
        .input-group input {
            width: 100%;
            padding: 12px;
            border: 2px solid #e0e0e0;
            border-radius: 10px;
            font-size: 1em;
            transition: all 0.3s ease;
        }

        .input-group select:focus,
        .input-group input:focus {
            outline: none;
            border-color: #667eea;
            box-shadow: 0 0 0 3px rgba(102, 126, 234, 0.1);
        }

        .generate-btn {
            width: 100%;
            padding: 18px 30px;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            border: none;
            border-radius: 12px;
            font-size: 1.1em;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s ease;
            position: relative;
            overflow: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 12px;
        }

        .generate-btn::before {
            content: '';
            position: absolute;
            top: -50%;
            left: -50%;
            width: 200%;
            height: 200%;
            background: radial-gradient(circle, rgba(255,255,255,0.1) 0%, transparent 70%);
            opacity: 0;
            transition: opacity 0.3s ease;
        }

        .generate-btn:hover::before {
            opacity: 1;
        }

        .generate-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(102, 126, 234, 0.5);
        }

        .generate-btn:active {
            transform: translateY(-1px);
        }

        .generate-btn:disabled {
            opacity: 0.6;
            cursor: not-allowed;
        }

        .btn-icon {
            width: 24px;
            height: 24px;
            position: relative;
            display: flex;
            align-items: center;
            justify-content: center;
            flex-shrink: 0;
        }

        .rocket-icon {
            position: relative;
            width: 20px;
            height: 24px;
        }

        .rocket-icon::before {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 12px;
            height: 16px;
            background: white;
            clip-path: polygon(50% 0%, 0% 100%, 100% 100%);
        }

        .rocket-icon::after {
            content: '';
            position: absolute;
            top: 2px;
            left: 50%;
            transform: translateX(-50%);
            width: 6px;
            height: 6px;
            background: #667eea;
            border-radius: 50%;
        }

        .generate-btn.loading .rocket-icon {
            animation: rocketLaunch 1.5s ease-in-out infinite;
        }

        @keyframes rocketLaunch {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-5px); }
        }

        .sparkle {
            position: absolute;
            width: 4px;
            height: 4px;
            background: white;
            border-radius: 50%;
            animation: sparkle 2s ease-in-out infinite;
        }

        .sparkle:nth-child(1) { top: 20%; right: 15%; animation-delay: 0s; }
        .sparkle:nth-child(2) { top: 60%; right: 25%; animation-delay: 0.3s; }
        .sparkle:nth-child(3) { top: 40%; left: 20%; animation-delay: 0.6s; }

        @keyframes sparkle {
            0%, 100% { opacity: 0; transform: scale(0); }
            50% { opacity: 1; transform: scale(1); }
        }

        .ideas-list {
            background: white;
            border-radius: 20px;
            padding: 30px;
            box-shadow: 0 10px 40px rgba(0,0,0,0.2);
            max-height: 700px;
            overflow-y: auto;
        }

        .idea-card {
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
            border-radius: 15px;
            padding: 20px;
            margin-bottom: 20px;
            animation: slideIn 0.5s ease;
            position: relative;
            border-right: 5px solid #667eea;
        }

        .idea-card:hover {
            transform: translateX(-5px);
            box-shadow: 0 5px 20px rgba(0,0,0,0.15);
            transition: all 0.3s ease;
        }

        .idea-title {
            font-size: 1.2em;
            font-weight: 700;
            color: #333;
            margin-bottom: 10px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .idea-content {
            color: #555;
            line-height: 1.6;
            margin-bottom: 10px;
        }

        .hashtags {
            display: flex;
            flex-wrap: wrap;
            gap: 8px;
            margin-top: 15px;
        }

        .hashtag {
            background: #667eea;
            color: white;
            padding: 5px 12px;
            border-radius: 20px;
            font-size: 0.9em;
            font-weight: 600;
        }

        .delete-btn {
            position: absolute;
            top: 15px;
            left: 15px;
            background: linear-gradient(135deg, #ff4757 0%, #ff3838 100%);
            color: white;
            border: none;
            border-radius: 50%;
            width: 36px;
            height: 36px;
            cursor: pointer;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 2px 8px rgba(255, 71, 87, 0.3);
        }

        .delete-btn::before,
        .delete-btn::after {
            content: '';
            position: absolute;
            width: 14px;
            height: 2px;
            background: white;
            border-radius: 1px;
        }

        .delete-btn::before {
            transform: rotate(45deg);
        }

        .delete-btn::after {
            transform: rotate(-45deg);
        }

        .delete-btn:hover {
            transform: rotate(90deg) scale(1.15);
            box-shadow: 0 4px 15px rgba(255, 71, 87, 0.5);
        }

        .empty-state {
            text-align: center;
            padding: 60px 20px;
            color: #999;
        }

        .empty-state-icon {
            font-size: 4em;
            margin-bottom: 20px;
            opacity: 0.3;
        }

        .stats {
            display: flex;
            justify-content: space-around;
            margin-bottom: 20px;
            padding: 15px;
            background: rgba(102, 126, 234, 0.1);
            border-radius: 12px;
        }

        .stat-item {
            text-align: center;
        }

        .stat-number {
            font-size: 2em;
            font-weight: 700;
            color: #667eea;
        }

        .stat-label {
            font-size: 0.9em;
            color: #666;
        }

        @keyframes fadeInDown {
            from {
                opacity: 0;
                transform: translateY(-30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes slideIn {
            from {
                opacity: 0;
                transform: translateX(30px);
            }
            to {
                opacity: 1;
                transform: translateX(0);
            }
        }

        @media (max-width: 768px) {
            .main-content {
                grid-template-columns: 1fr;
            }

            .header h1 {
                font-size: 1.8em;
            }

            .header p {
                font-size: 1em;
            }
        }

        .clear-all-btn {
            width: 100%;
            padding: 14px 20px;
            background: linear-gradient(135deg, #ff4757 0%, #ff3838 100%);
            color: white;
            border: none;
            border-radius: 10px;
            font-size: 1em;
            font-weight: 600;
            cursor: pointer;
            margin-bottom: 20px;
            transition: all 0.3s ease;
            display: flex;
            align-items: center;
            justify-content: center;
            gap: 10px;
            box-shadow: 0 3px 10px rgba(255, 71, 87, 0.3);
        }

        .clear-all-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(255, 71, 87, 0.5);
        }

        .trash-icon {
            width: 18px;
            height: 20px;
            position: relative;
            display: inline-block;
        }

        .trash-icon::before {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 18px;
            height: 16px;
            background: white;
            border-radius: 0 0 3px 3px;
            clip-path: polygon(15% 0%, 85% 0%, 100% 100%, 0% 100%);
        }

        .trash-icon::after {
            content: '';
            position: absolute;
            top: 0;
            left: 3px;
            width: 12px;
            height: 3px;
            background: white;
            border-radius: 2px 2px 0 0;
        }

        .toast {
            position: fixed;
            top: 20px;
            right: 20px;
            background: #10ac84;
            color: white;
            padding: 15px 25px;
            border-radius: 10px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.3);
            animation: slideInRight 0.5s ease;
            z-index: 1000;
        }

        @keyframes slideInRight {
            from {
                transform: translateX(400px);
                opacity: 0;
            }
            to {
                transform: translateX(0);
                opacity: 1;
            }
        }
    </style>
</head>
<body>
    <div class="language-switcher">
        <button class="lang-btn" id="langBtn">
            <span class="globe-icon">
                <span class="globe-line"></span>
            </span>
            <span id="langText">English</span>
        </button>
    </div>

    <div class="container">
        <div class="header">
            <h1 id="mainTitle">
                <span class="header-icon">
                    <span class="camera-icon">
                        <span class="camera-lens"></span>
                    </span>
                </span>
                <span id="titleText">مولد أفكار المحتوى الإبداعي</span>
            </h1>
            <p id="subtitle">ولّد أفكار فيديوهات احترافية مع عناوين جذابة وهاشتاغات في ثوانٍ معدودة</p>
        </div>

        <div class="main-content">
            <div class="generator-section">
                <h2 class="section-title" id="generateSectionTitle">
                    <span class="title-icon">
                        <span class="magic-wand-icon">
                            <span class="star-particle"></span>
                            <span class="star-particle"></span>
                            <span class="star-particle"></span>
                        </span>
                    </span>
                    <span id="generateTitleText">توليد فكرة جديدة</span>
                </h2>

                <div class="input-group">
                    <label id="contentTypeLabel">نوع المحتوى</label>
                    <select id="contentType">
                        <option value="educational">تعليمي</option>
                        <option value="entertainment">ترفيهي</option>
                        <option value="motivational">تحفيزي</option>
                        <option value="tech">تقني</option>
                        <option value="cooking">طبخ</option>
                        <option value="travel">سفر</option>
                        <option value="sports">رياضة</option>
                        <option value="fashion">موضة</option>
                        <option value="health">صحة</option>
                        <option value="business">أعمال</option>
                    </select>
                </div>

                <div class="input-group">
                    <label id="platformLabel">المنصة المستهدفة</label>
                    <select id="platform">
                        <option value="youtube">يوتيوب</option>
                        <option value="tiktok">تيك توك</option>
                        <option value="instagram">إنستغرام</option>
                        <option value="snapchat">سناب شات</option>
                        <option value="facebook">فيسبوك</option>
                    </select>
                </div>

                <div class="input-group">
                    <label id="customTopicLabel">موضوع إضافي (اختياري)</label>
                    <input type="text" id="customTopic" placeholder="مثال: نصائح للمبتدئين، أفكار إبداعية...">
                </div>

                <button class="generate-btn" id="generateBtn">
                    <span class="btn-icon">
                        <span class="rocket-icon"></span>
                    </span>
                    <span class="sparkle"></span>
                    <span class="sparkle"></span>
                    <span class="sparkle"></span>
                    <span id="generateBtnText">توليد فكرة إبداعية</span>
                </button>
            </div>

            <div class="ideas-list">
                <h2 class="section-title" id="savedSectionTitle">
                    <span class="title-icon">
                        <span class="lightbulb-icon"></span>
                    </span>
                    <span id="savedTitleText">أفكارك المحفوظة</span>
                </h2>

                <div class="stats">
                    <div class="stat-item">
                        <div class="stat-number" id="totalIdeas">0</div>
                        <div class="stat-label" id="totalLabel">فكرة محفوظة</div>
                    </div>
                    <div class="stat-item">
                        <div class="stat-number" id="todayIdeas">0</div>
                        <div class="stat-label" id="todayLabel">اليوم</div>
                    </div>
                </div>

                <button class="clear-all-btn" id="clearAllBtn" style="display: none;">
                    <span class="trash-icon"></span>
                    <span id="clearBtnText">حذف جميع الأفكار</span>
                </button>

                <div id="ideasContainer">
                    <div class="empty-state">
                        <div class="empty-state-icon">
                            <svg width="80" height="80" viewBox="0 0 80 80" fill="none" xmlns="http://www.w3.org/2000/svg">
                                <rect x="10" y="20" width="60" height="45" rx="5" fill="#e0e0e0"/>
                                <rect x="15" y="25" width="50" height="35" rx="3" fill="#f5f5f5"/>
                                <circle cx="40" cy="42" r="8" fill="#667eea" opacity="0.3"/>
                                <path d="M40 35 L45 42 L40 49 L35 42 Z" fill="#667eea" opacity="0.5"/>
                            </svg>
                        </div>
                        <h3 id="emptyTitle">لا توجد أفكار محفوظة بعد</h3>
                        <p id="emptyDesc">ابدأ بتوليد أفكار جديدة لمحتواك الإبداعي!</p>
                    </div>
                </div>
            </div>
        </div>
    </div>

    <script>
        // نظام اللغات
        let currentLang = localStorage.getItem('appLanguage') || 'ar';

        const translations = {
            ar: {
                langBtn: 'English',
                title: 'مولد أفكار المحتوى الإبداعي',
                subtitle: 'ولّد أفكار فيديوهات احترافية مع عناوين جذابة وهاشتاغات في ثوانٍ معدودة',
                generateTitle: 'توليد فكرة جديدة',
                contentType: 'نوع المحتوى',
                platform: 'المنصة المستهدفة',
                customTopic: 'موضوع إضافي (اختياري)',
                topicPlaceholder: 'مثال: نصائح للمبتدئين، أفكار إبداعية...',
                generateBtn: 'توليد فكرة إبداعية',
                savedIdeas: 'أفكارك المحفوظة',
                totalLabel: 'فكرة محفوظة',
                todayLabel: 'اليوم',
                clearAll: 'حذف جميع الأفكار',
                emptyTitle: 'لا توجد أفكار محفوظة بعد',
                emptyDesc: 'ابدأ بتوليد أفكار جديدة لمحتواك الإبداعي!',
                generating: 'جارِ التوليد...',
                deleteSuccess: 'تم حذف الفكرة بنجاح',
                clearSuccess: 'تم حذف جميع الأفكار',
                generateSuccess: 'تم توليد فكرة جديدة بنجاح',
                generateError: 'حدث خطأ في التوليد. حاول مرة أخرى',
                confirmDelete: 'هل أنت متأكد من حذف جميع الأفكار؟',
                switchedTo: 'تم التبديل إلى العربية',
                types: {
                    educational: 'تعليمي',
                    entertainment: 'ترفيهي',
                    motivational: 'تحفيزي',
                    tech: 'تقني',
                    cooking: 'طبخ',
                    travel: 'سفر',
                    sports: 'رياضة',
                    fashion: 'موضة',
                    health: 'صحة',
                    business: 'أعمال'
                },
                platforms: {
                    youtube: 'يوتيوب',
                    tiktok: 'تيك توك',
                    instagram: 'إنستغرام',
                    snapchat: 'سناب شات',
                    facebook: 'فيسبوك'
                }
            },
            en: {
                langBtn: 'العربية',
                title: 'Content Ideas Generator',
                subtitle: 'Generate professional video ideas with catchy titles and hashtags in seconds',
                generateTitle: 'Generate New Idea',
                contentType: 'Content Type',
                platform: 'Target Platform',
                customTopic: 'Custom Topic (Optional)',
                topicPlaceholder: 'Example: Tips for beginners, creative ideas...',
                generateBtn: 'Generate Creative Idea',
                savedIdeas: 'Your Saved Ideas',
                totalLabel: 'Saved Ideas',
                todayLabel: 'Today',
                clearAll: 'Delete All Ideas',
                emptyTitle: 'No saved ideas yet',
                emptyDesc: 'Start generating new ideas for your creative content!',
                generating: 'Generating...',
                deleteSuccess: 'Idea deleted successfully',
                clearSuccess: 'All ideas deleted',
                generateSuccess: 'New idea generated successfully',
                generateError: 'Generation error. Please try again',
                confirmDelete: 'Are you sure you want to delete all ideas?',
                switchedTo: 'Switched to English',
                types: {
                    educational: 'Educational',
                    entertainment: 'Entertainment',
                    motivational: 'Motivational',
                    tech: 'Tech',
                    cooking: 'Cooking',
                    travel: 'Travel',
                    sports: 'Sports',
                    fashion: 'Fashion',
                    health: 'Health',
                    business: 'Business'
                },
                platforms: {
                    youtube: 'YouTube',
                    tiktok: 'TikTok',
                    instagram: 'Instagram',
                    snapchat: 'Snapchat',
                    facebook: 'Facebook'
                }
            }
        };

        // تطبيق الترجمة
        function applyTranslation() {
            const t = translations[currentLang];
            
            // تغيير اتجاه الصفحة
            document.documentElement.dir = currentLang === 'ar' ? 'rtl' : 'ltr';
            document.documentElement.lang = currentLang;
            document.body.style.direction = currentLang === 'ar' ? 'rtl' : 'ltr';
            
            // تغيير موقع زر اللغة بشكل آمن
            try {
                const langSwitcher = document.querySelector('.language-switcher');
                if (langSwitcher) {
                    if (currentLang === 'ar') {
                        langSwitcher.style.left = '20px';
                        langSwitcher.style.right = 'auto';
                    } else {
                        langSwitcher.style.right = '20px';
                        langSwitcher.style.left = 'auto';
                    }
                }
            } catch (error) {
                console.log('Language switcher positioning error:', error);
            }
            
            // تحديث النصوص باستخدام IDs
            const elements = {
                'langText': t.langBtn,
                'titleText': t.title,
                'subtitle': t.subtitle,
                'generateTitleText': t.generateTitle,
                'savedTitleText': t.savedIdeas,
                'contentTypeLabel': t.contentType,
                'platformLabel': t.platform,
                'customTopicLabel': t.customTopic,
                'generateBtnText': t.generateBtn,
                'totalLabel': t.totalLabel,
                'todayLabel': t.todayLabel,
                'clearBtnText': t.clearAll,
                'emptyTitle': t.emptyTitle,
                'emptyDesc': t.emptyDesc
            };
            
            // تحديث كل عنصر بشكل آمن
            for (const [id, text] of Object.entries(elements)) {
                const element = document.getElementById(id);
                if (element) {
                    element.textContent = text;
                }
            }
            
            // تحديث placeholder
            const customTopicInput = document.getElementById('customTopic');
            if (customTopicInput) {
                customTopicInput.placeholder = t.topicPlaceholder;
            }
            
            // تحديث القوائم
            const contentSelect = document.getElementById('contentType');
            if (contentSelect && contentSelect.options) {
                contentSelect.options[0].text = t.types.educational;
                contentSelect.options[1].text = t.types.entertainment;
                contentSelect.options[2].text = t.types.motivational;
                contentSelect.options[3].text = t.types.tech;
                contentSelect.options[4].text = t.types.cooking;
                contentSelect.options[5].text = t.types.travel;
                contentSelect.options[6].text = t.types.sports;
                contentSelect.options[7].text = t.types.fashion;
                contentSelect.options[8].text = t.types.health;
                contentSelect.options[9].text = t.types.business;
            }
            
            const platformSelect = document.getElementById('platform');
            if (platformSelect && platformSelect.options) {
                platformSelect.options[0].text = t.platforms.youtube;
                platformSelect.options[1].text = t.platforms.tiktok;
                platformSelect.options[2].text = t.platforms.instagram;
                platformSelect.options[3].text = t.platforms.snapchat;
                platformSelect.options[4].text = t.platforms.facebook;
            }
            
            // تحديث الحالة الفارغة إذا كانت موجودة
            displayIdeas();
        }

        // تبديل اللغة
        document.getElementById('langBtn').addEventListener('click', () => {
            currentLang = currentLang === 'ar' ? 'en' : 'ar';
            localStorage.setItem('appLanguage', currentLang);
            applyTranslation();
            showToast(translations[currentLang].switchedTo);
        });

        // تخزين الأفكار
        let savedIdeas = JSON.parse(localStorage.getItem('contentIdeas')) || [];
        let todayCount = 0;

        // تحديث العداد اليومي
        function updateTodayCount() {
            const today = new Date().toDateString();
            const todayIdeas = savedIdeas.filter(idea => 
                new Date(idea.timestamp).toDateString() === today
            );
            todayCount = todayIdeas.length;
            document.getElementById('todayIdeas').textContent = todayCount;
        }

        // عرض الأفكار المحفوظة
        function displayIdeas() {
            const container = document.getElementById('ideasContainer');
            const clearBtn = document.getElementById('clearAllBtn');
            const t = translations[currentLang];
            
            if (savedIdeas.length === 0) {
                container.innerHTML = `
                    <div class="empty-state">
                        <div class="empty-state-icon">
                            <svg width="80" height="80" viewBox="0 0 80 80" fill="none" xmlns="http://www.w3.org/2000/svg">
                                <rect x="10" y="20" width="60" height="45" rx="5" fill="#e0e0e0"/>
                                <rect x="15" y="25" width="50" height="35" rx="3" fill="#f5f5f5"/>
                                <circle cx="40" cy="42" r="8" fill="#667eea" opacity="0.3"/>
                                <path d="M40 35 L45 42 L40 49 L35 42 Z" fill="#667eea" opacity="0.5"/>
                            </svg>
                        </div>
                        <h3>${t.emptyTitle}</h3>
                        <p>${t.emptyDesc}</p>
                    </div>
                `;
                clearBtn.style.display = 'none';
            } else {
                container.innerHTML = savedIdeas.map((idea, index) => `
                    <div class="idea-card">
                        <button class="delete-btn" onclick="deleteIdea(${index})"></button>
                        <div class="idea-title">
                            <span style="font-size: 1.3em;">${idea.emoji || '✦'}</span>
                            <span>${idea.title}</span>
                        </div>
                        <div class="idea-content">${idea.content}</div>
                        <div class="hashtags">
                            ${idea.hashtags.map(tag => `<span class="hashtag">${tag}</span>`).join('')}
                        </div>
                    </div>
                `).join('');
                clearBtn.style.display = 'block';
            }

            document.getElementById('totalIdeas').textContent = savedIdeas.length;
            updateTodayCount();
        }

        // حذف فكرة
        function deleteIdea(index) {
            const t = translations[currentLang];
            savedIdeas.splice(index, 1);
            localStorage.setItem('contentIdeas', JSON.stringify(savedIdeas));
            displayIdeas();
            showToast(t.deleteSuccess);
        }

        // حذف جميع الأفكار
        document.getElementById('clearAllBtn').addEventListener('click', () => {
            const t = translations[currentLang];
            if (confirm(t.confirmDelete)) {
                savedIdeas = [];
                localStorage.setItem('contentIdeas', JSON.stringify(savedIdeas));
                displayIdeas();
                showToast(t.clearSuccess);
            }
        });

        // إظهار إشعار
        function showToast(message) {
            const toast = document.createElement('div');
            toast.className = 'toast';
            toast.textContent = message;
            document.body.appendChild(toast);

            setTimeout(() => {
                toast.remove();
            }, 3000);
        }

        // توليد فكرة بواسطة AI
        async function generateIdea() {
            const t = translations[currentLang];
            const btn = document.getElementById('generateBtn');
            const contentType = document.getElementById('contentType').value;
            const platform = document.getElementById('platform').value;
            const customTopic = document.getElementById('customTopic').value;

            btn.disabled = true;
            btn.classList.add('loading');
            document.getElementById('generateBtnText').textContent = t.generating;

            try {
                const promptLang = currentLang === 'ar' ? 'Arabic' : 'English';
                const prompt = `You are a content creation expert. Generate a ${contentType} video idea for ${platform}${customTopic ? ' about: ' + customTopic : ''}.

Provide the answer in JSON format only, with no additional text or markdown:

{
  "title": "Catchy and short video title (max 60 characters) in ${promptLang}",
  "content": "Detailed description of the idea and how to execute it (100-150 words) in ${promptLang}",
  "hashtags": ["hashtag1", "hashtag2", "hashtag3", "hashtag4", "hashtag5"] in ${promptLang},
  "emoji": "Suitable emoji for the idea"
}

Make sure all content is in ${promptLang} and suitable for the ${currentLang === 'ar' ? 'Arab region' : 'global audience'}.`;

                const response = await fetch("https://api.anthropic.com/v1/messages", {
                    method: "POST",
                    headers: {
                        "Content-Type": "application/json",
                    },
                    body: JSON.stringify({
                        model: "claude-sonnet-4-20250514",
                        max_tokens: 1000,
                        messages: [
                            { role: "user", content: prompt }
                        ],
                    })
                });

                const data = await response.json();
                const aiResponse = data.content[0].text;
                
                // تنظيف الاستجابة من أي علامات markdown
                const cleanResponse = aiResponse.replace(/```json\n?|\n?```/g, '').trim();
                const ideaData = JSON.parse(cleanResponse);

                // إضافة timestamp
                ideaData.timestamp = new Date().toISOString();
                ideaData.contentType = contentType;
                ideaData.platform = platform;

                // حفظ الفكرة
                savedIdeas.unshift(ideaData);
                localStorage.setItem('contentIdeas', JSON.stringify(savedIdeas));
                displayIdeas();

                showToast(t.generateSuccess);

                // مسح الحقل الاختياري
                document.getElementById('customTopic').value = '';

            } catch (error) {
                console.error('Error:', error);
                showToast(t.generateError);
            } finally {
                btn.disabled = false;
                btn.classList.remove('loading');
                document.getElementById('generateBtnText').textContent = t.generateBtn;
            }
        }

        // ربط زر التوليد
        document.getElementById('generateBtn').addEventListener('click', generateIdea);

        // تطبيق اللغة المحفوظة عند التحميل
        applyTranslation();
        
        // عرض الأفكار عند تحميل الصفحة
        displayIdeas();

        // اختصار لوحة المفاتيح (Ctrl/Cmd + Enter)
        document.addEventListener('keydown', (e) => {
            if ((e.ctrlKey || e.metaKey) && e.key === 'Enter') {
                generateIdea();
            }
        });
    </script>
</body>
</html>
