<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>睡眠健康测试 | 了解你的睡眠质量</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
            color: #333;
        }

        .container {
            max-width: 680px;
            margin: 0 auto;
            background: #fff;
            border-radius: 20px;
            box-shadow: 0 20px 60px rgba(0,0,0,0.3);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 40px 30px;
            text-align: center;
        }

        .header h1 {
            font-size: 28px;
            margin-bottom: 10px;
        }

        .header p {
            font-size: 14px;
            opacity: 0.9;
        }

        .moon-icon {
            font-size: 48px;
            margin-bottom: 15px;
        }

        .progress-container {
            padding: 20px 30px 0;
        }

        .progress-bar {
            height: 6px;
            background: #e0e0e0;
            border-radius: 3px;
            overflow: hidden;
        }

        .progress-fill {
            height: 100%;
            background: linear-gradient(90deg, #667eea, #764ba2);
            border-radius: 3px;
            transition: width 0.3s ease;
        }

        .progress-text {
            text-align: right;
            font-size: 12px;
            color: #999;
            margin-top: 8px;
        }

        .quiz-container {
            padding: 30px;
        }

        .question-card {
            display: none;
            animation: fadeIn 0.4s ease;
        }

        .question-card.active {
            display: block;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .question-number {
            display: inline-block;
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            padding: 4px 12px;
            border-radius: 20px;
            font-size: 12px;
            margin-bottom: 15px;
        }

        .question-text {
            font-size: 18px;
            font-weight: 600;
            margin-bottom: 25px;
            line-height: 1.6;
            color: #333;
        }

        .options {
            display: flex;
            flex-direction: column;
            gap: 12px;
        }

        .option-btn {
            padding: 16px 20px;
            border: 2px solid #e0e0e0;
            border-radius: 12px;
            background: #fff;
            cursor: pointer;
            transition: all 0.2s ease;
            text-align: left;
            font-size: 15px;
            display: flex;
            align-items: center;
            gap: 12px;
        }

        .option-btn:hover {
            border-color: #667eea;
            background: #f8f9ff;
            transform: translateX(5px);
        }

        .option-btn.selected {
            border-color: #667eea;
            background: linear-gradient(135deg, #667eea15, #764ba215);
        }

        .option-letter {
            width: 28px;
            height: 28px;
            border-radius: 50%;
            background: #e0e0e0;
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 600;
            font-size: 13px;
            flex-shrink: 0;
            transition: all 0.2s ease;
        }

        .option-btn:hover .option-letter,
        .option-btn.selected .option-letter {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
        }

        .nav-buttons {
            display: flex;
            justify-content: space-between;
            margin-top: 30px;
            padding-top: 20px;
            border-top: 1px solid #eee;
        }

        .nav-btn {
            padding: 12px 30px;
            border: none;
            border-radius: 25px;
            font-size: 15px;
            cursor: pointer;
            transition: all 0.2s ease;
        }

        .nav-btn:disabled {
            opacity: 0.4;
            cursor: not-allowed;
        }

        .btn-prev {
            background: #f0f0f0;
            color: #666;
        }

        .btn-prev:hover:not(:disabled) {
            background: #e0e0e0;
        }

        .btn-next {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
        }

        .btn-next:hover:not(:disabled) {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(102, 126, 234, 0.4);
        }

        .result-container {
            display: none;
            padding: 30px;
            animation: fadeIn 0.5s ease;
        }

        .result-container.active {
            display: block;
        }

        .result-header {
            text-align: center;
            margin-bottom: 30px;
        }

        .result-score {
            font-size: 64px;
            font-weight: 700;
            background: linear-gradient(135deg, #667eea, #764ba2);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }

        .result-level {
            font-size: 20px;
            font-weight: 600;
            margin-top: 10px;
        }

        .result-title {
            font-size: 16px;
            color: #666;
            margin-top: 5px;
        }

        .result-section {
            background: #f8f9fa;
            border-radius: 12px;
            padding: 20px;
            margin-bottom: 20px;
        }

        .result-section h3 {
            font-size: 16px;
            margin-bottom: 12px;
            color: #333;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .result-section p {
            font-size: 14px;
            line-height: 1.8;
            color: #555;
        }

        .dimension-bar {
            margin-bottom: 15px;
        }

        .dimension-label {
            display: flex;
            justify-content: space-between;
            font-size: 13px;
            margin-bottom: 6px;
        }

        .dimension-track {
            height: 8px;
            background: #e0e0e0;
            border-radius: 4px;
            overflow: hidden;
        }

        .dimension-fill {
            height: 100%;
            border-radius: 4px;
            transition: width 1s ease;
        }

        .dimension-high .dimension-fill {
            background: linear-gradient(90deg, #ff6b6b, #ee5a24);
        }

        .dimension-mid .dimension-fill {
            background: linear-gradient(90deg, #feca57, #ff9f43);
        }

        .dimension-low .dimension-fill {
            background: linear-gradient(90deg, #48dbfb, #0abde3);
        }

        .warning-box {
            background: #fff3cd;
            border-left: 4px solid #ffc107;
            padding: 15px;
            border-radius: 0 8px 8px 0;
            margin-bottom: 15px;
        }

        .warning-box p {
            font-size: 13px;
            color: #856404;
            margin: 0;
        }

        .suggestions-list {
            list-style: none;
        }

        .suggestions-list li {
            padding: 10px 0;
            padding-left: 28px;
            position: relative;
            font-size: 14px;
            color: #555;
            border-bottom: 1px solid #eee;
        }

        .suggestions-list li:last-child {
            border-bottom: none;
        }

        .suggestions-list li::before {
            content: "✓";
            position: absolute;
            left: 0;
            color: #667eea;
            font-weight: bold;
        }

        .action-plan {
            background: linear-gradient(135deg, #667eea10, #764ba210);
            border-radius: 12px;
            padding: 20px;
            margin-bottom: 20px;
        }

        .action-plan h3 {
            margin-bottom: 15px;
        }

        .action-item {
            display: flex;
            gap: 12px;
            margin-bottom: 12px;
            align-items: flex-start;
        }

        .action-day {
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            padding: 4px 10px;
            border-radius: 15px;
            font-size: 12px;
            white-space: nowrap;
            flex-shrink: 0;
        }

        .action-text {
            font-size: 13px;
            color: #555;
            line-height: 1.6;
        }

        .disclaimer {
            background: #f8f9fa;
            border-radius: 8px;
            padding: 15px;
            font-size: 12px;
            color: #999;
            line-height: 1.6;
            text-align: center;
        }

        .restart-btn {
            display: block;
            width: 100%;
            padding: 15px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            border: none;
            border-radius: 12px;
            font-size: 16px;
            cursor: pointer;
            margin-top: 20px;
            transition: all 0.2s ease;
        }

        .restart-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 20px rgba(102, 126, 234, 0.4);
        }

        .start-container {
            padding: 40px 30px;
            text-align: center;
        }

        .start-container h2 {
            font-size: 22px;
            margin-bottom: 15px;
        }

        .start-container p {
            font-size: 14px;
            color: #666;
            line-height: 1.8;
            margin-bottom: 10px;
        }

        .start-features {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin: 25px 0;
        }

        .feature {
            text-align: center;
        }

        .feature-icon {
            font-size: 32px;
            margin-bottom: 8px;
        }

        .feature-text {
            font-size: 12px;
            color: #999;
        }

        .start-btn {
            padding: 16px 50px;
            background: linear-gradient(135deg, #667eea, #764ba2);
            color: white;
            border: none;
            border-radius: 30px;
            font-size: 17px;
            cursor: pointer;
            transition: all 0.2s ease;
            margin-top: 20px;
        }

        .start-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(102, 126, 234, 0.4);
        }

        @media (max-width: 480px) {
            .header h1 { font-size: 22px; }
            .question-text { font-size: 16px; }
            .result-score { font-size: 48px; }
            .start-features { gap: 20px; }
        }
    </style>
</head>
<body>
    <div class="container">
        <div class="header">
            <div class="moon-icon">🌙</div>
            <h1>睡眠健康测试</h1>
            <p>20道题，了解你的睡眠质量</p>
        </div>

        <div class="start-container" id="startPage">
            <h2>你睡得还好吗？</h2>
            <p>通过这个专业的睡眠健康评估，了解你的睡眠状况，获得个性化的改善建议。</p>

            <div class="start-features">
                <div class="feature">
                    <div class="feature-icon">📋</div>
                    <div class="feature-text">20道专业题目</div>
                </div>
                <div class="feature">
                    <div class="feature-icon">📊</div>
                    <div class="feature-text">5大维度分析</div>
                </div>
                <div class="feature">
                    <div class="feature-icon">💡</div>
                    <div class="feature-text">个性化建议</div>
                </div>
            </div>

            <p style="font-size:12px;color:#999;">测试约需3-5分钟，请根据最近一个月的实际情况作答</p>

            <button class="start-btn" onclick="startQuiz()">开始测试</button>
        </div>

        <div class="progress-container" id="progressContainer" style="display:none;">
            <div class="progress-bar">
                <div class="progress-fill" id="progressFill" style="width: 0%"></div>
            </div>
            <div class="progress-text" id="progressText">第 1 / 20 题</div>
        </div>

        <div class="quiz-container" id="quizContainer" style="display:none;">
            <div id="questionsList"></div>

            <div class="nav-buttons">
                <button class="nav-btn btn-prev" id="prevBtn" onclick="prevQuestion()" disabled>上一题</button>
                <button class="nav-btn btn-next" id="nextBtn" onclick="nextQuestion()" disabled>下一题</button>
            </div>
        </div>

        <div class="result-container" id="resultContainer"></div>
    </div>

    <script>
        var questions = [
            { id: 1, text: "我入睡需要很长时间" },
            { id: 2, text: "我半夜容易醒来，且难以再入睡" },
            { id: 3, text: "我早上醒来仍觉得疲惫" },
            { id: 4, text: "我的睡眠时间不规律" },
            { id: 5, text: "我会因为想事情而睡不着" },
            { id: 6, text: "我需要靠药物或者酒精才能入睡" },
            { id: 7, text: "我白天容易犯困" },
            { id: 8, text: "我的睡眠容易被轻微声音或光线打断" },
            { id: 9, text: "我经常熬夜到很晚" },
            { id: 10, text: "我醒来后很难重新进入睡眠" },
            { id: 11, text: "我觉得自己的睡眠质量不好" },
            { id: 12, text: "我会在白天补觉，影响晚上入睡" },
            { id: 13, text: "我睡前会长时间刷手机" },
            { id: 14, text: "我有时整夜都睡不踏实" },
            { id: 15, text: "我的作息和身体需要不一致" },
            { id: 16, text: "我会因为睡眠问题影响情绪" },
            { id: 17, text: "我需要闹钟多次才能起床" },
            { id: 18, text: "我周末会睡很久来补觉" },
            { id: 19, text: "我在床上常常思绪停不下来" },
            { id: 20, text: "我总体对自己的睡眠不满意" }
        ];

        var options = [
            { letter: "A", text: "从不", score: 0 },
            { letter: "B", text: "偶尔", score: 1 },
            { letter: "C", text: "有时", score: 2 },
            { letter: "D", text: "经常", score: 3 },
            { letter: "E", text: "总是", score: 4 }
        ];

        var dimensions = {
            "入睡与睡前思绪": { questions: [1, 5, 10, 19], max: 16, icon: "🧠" },
            "夜间中断与主观质量": { questions: [2, 8, 11, 14, 20], max: 20, icon: "🌙" },
            "日间功能与情绪": { questions: [3, 7, 16, 17], max: 16, icon: "☀️" },
            "作息规律与补觉": { questions: [4, 9, 12, 15, 18], max: 20, icon: "⏰" },
            "睡前行为与依赖": { questions: [6, 13], max: 8, icon: "📱" }
        };

        var results = {
            low: {
                range: "0-19分",
                level: "睡眠状态较好，轻微波动",
                title: "你的睡眠整体较稳，偶尔波动",
                analysis: "你的睡眠困扰总体较少，大部分问题只是偶尔出现。说明你的作息、入睡能力和睡眠维持能力整体尚可，但可能在某些阶段会因为压力、屏幕使用、作息波动而出现短暂睡眠变差。",
                explanation: "偶尔入睡慢、偶尔夜醒并不等于失眠。真正需要关注的是频率、持续时间，以及是否影响白天功能。你目前更适合维持好习惯和提前预防，不需要过度焦虑。",
                suggestions: [
                    "保持每天相对固定的起床时间，周末尽量不超过1小时",
                    "起床后尽量接触自然光10-20分钟",
                    "睡前1小时降低屏幕和信息刺激",
                    "咖啡因尽量在下午2点前结束",
                    "如果某段时间压力大，提前做担忧清单和放松练习"
                ]
            },
            mild: {
                range: "20-39分",
                level: "轻度睡眠困扰",
                title: "你的睡眠有一些小卡点",
                analysis: "你已经出现了一些可被识别的睡眠卡点，可能是入睡慢、睡前刷手机、作息不规律、偶尔夜醒或白天犯困。整体还没有到很严重的程度，但如果不调整，容易在压力期加重。",
                explanation: "这个阶段最关键的不是强迫自己早睡，而是把起床时间、光照、咖啡因、午睡、睡前屏幕这几个杠杆调稳。睡眠是一个节律系统，固定起床时间往往比强迫入睡更有效。",
                suggestions: [
                    "先做7天睡眠日记，记录上床、起床、夜醒、午睡、咖啡因、屏幕和情绪",
                    "固定起床时间，哪怕前一晚没睡好也尽量按时起",
                    "午睡控制在20-30分钟，尽量在下午2点前；失眠明显时可暂时不午睡",
                    "睡前1小时把手机放到客厅或卧室外",
                    "睡不着超过20分钟，离开床，在昏暗环境做无聊的事，困了再回床",
                    "周末补觉不超过1小时，困了用短午睡替代"
                ]
            },
            moderate: {
                range: "40-59分",
                level: "中度睡眠困扰",
                title: "你的睡眠正在反复打扰你",
                analysis: "你的睡眠困扰已经涉及多个维度，可能同时存在入睡困难、夜醒、日间疲惫、作息不规律或睡前屏幕使用。睡眠已经开始影响白天状态，单靠早点睡通常不够。",
                explanation: "这个阶段建议采用更系统的行为调整，核心是：固定起床、积累睡眠压力、重建床与睡眠的联系、减少白天补觉和咖啡因干扰。如果持续超过1个月，或白天功能明显受影响，建议就医或接受失眠认知行为治疗（CBT-I）相关指导。",
                suggestions: [
                    "连续记录2周睡眠日记，找出最突出的维度",
                    "固定起床时间，周末波动不超过1小时",
                    "白天不长时间补觉；若必须午睡，控制在20分钟内",
                    "咖啡因截止到下午2点前；避免用酒精助眠",
                    "睡前1小时做低刺激仪式：洗漱、拉伸、纸质书、轻音乐",
                    "床只用于睡眠和亲密，不刷手机、不办公、不吃饭",
                    "夜间醒来不看时间，把钟表移出视线",
                    "若20分钟仍睡不着，离床做安静无聊的事，困了再回",
                    "运动安排在白天，睡前3小时避免剧烈运动",
                    "如Q6非从不，建议咨询医生或药师"
                ]
            },
            severe: {
                range: "60-80分",
                level: "重度睡眠困扰",
                title: "你的睡眠需要认真被照顾",
                analysis: "你的睡眠困扰频率高、覆盖范围广，可能已经明显影响日间功能、情绪和生活质量。部分题目如药物/酒精助眠、整夜不踏实、情绪受影响，需要特别重视。",
                explanation: "高分不代表一定患有某种疾病，但说明你的睡眠问题已经值得系统评估。建议优先排除失眠障碍、睡眠呼吸暂停、焦虑抑郁、药物/酒精影响等因素。行为调整仍然重要，但更适合在医生或专业人员指导下进行。",
                suggestions: [
                    "建议尽快就医：睡眠门诊、精神心理科、呼吸科或全科均可作为入口",
                    "就诊前连续记录1-2周睡眠日记，带上药物/酒精使用情况",
                    "不要自行长期使用酒精助眠，不要自行增加助眠药物剂量",
                    "白天避免长时间卧床和长时间补觉",
                    "固定起床时间，白天接触自然光，晚上降低刺激",
                    "若情绪明显受影响，建议同时寻求心理支持",
                    "睡眠限制等强干预方法需专业指导，不建议自行极端压缩睡眠"
                ]
            }
        };

        var dimensionTips = {
            "入睡与睡前思绪": "你更容易在躺下后脑子停不下来。建议做睡前担忧清单、20分钟离床规则、4-6呼吸和渐进肌肉放松。不要在床上反复强迫自己入睡。",
            "夜间中断与主观质量": "你的睡眠连续性或主观质量是重点。建议优化遮光、噪音、温度，夜间醒来不看时间；若整夜不踏实频繁出现，建议就医排查。",
            "日间功能与情绪": "睡眠已经在影响白天状态和情绪。建议固定起床、白天光照、短午睡、适度运动；若情绪影响明显，建议寻求心理或医疗支持。",
            "作息规律与补觉": "你的生物钟可能被熬夜、白天补觉和周末补觉打乱。优先固定起床时间，周末补觉不超过1小时，白天补觉控制在20-30分钟。",
            "睡前行为与依赖": "睡前屏幕和药物/酒精助眠是需要优先处理的行为。建议睡前1小时手机外放；任何药物或酒精助眠都应咨询医生或药师。"
        };

        var actionPlan = [
            { day: "第1天", text: "记录基线：昨晚几点上床、几点睡着、夜醒几次、几点起、午睡、咖啡因、屏幕时间" },
            { day: "第2天", text: "设定固定起床时间；起床后30-60分钟内接触自然光10-20分钟" },
            { day: "第3天", text: "下午2点后不摄入咖啡因；睡前1小时手机放客厅" },
            { day: "第4天", text: "睡前10分钟写担忧清单；做5分钟4-6呼吸" },
            { day: "第5天", text: "练习20分钟离床规则：睡不着就离床，困了再回" },
            { day: "第6天", text: "优化卧室：遮光、耳塞/白噪音、把钟表移出视线" },
            { day: "第7天", text: "复盘睡眠日记：哪个维度最高？下周只改1-2个最重要的习惯" }
        ];

        var currentQuestion = 0;
        var answers = [];

        function init() {
            answers = new Array(20).fill(null);
        }

        function startQuiz() {
            document.getElementById('startPage').style.display = 'none';
            document.getElementById('progressContainer').style.display = 'block';
            document.getElementById('quizContainer').style.display = 'block';
            renderQuestions();
            showQuestion(0);
        }

        function renderQuestions() {
            var container = document.getElementById('questionsList');
            var html = '';

            for (var i = 0; i < questions.length; i++) {
                html += '<div class="question-card" data-index="' + i + '">';
                html += '<div class="question-number">第 ' + questions[i].id + ' 题 / 共 20 题</div>';
                html += '<div class="question-text">' + questions[i].text + '</div>';
                html += '<div class="options">';

                for (var j = 0; j < options.length; j++) {
                    html += '<button class="option-btn" onclick="selectOption(' + i + ', ' + options[j].score + ', this)">';
                    html += '<span class="option-letter">' + options[j].letter + '</span>';
                    html += '<span>' + options[j].text + '</span>';
                    html += '</button>';
                }

                html += '</div></div>';
            }

            container.innerHTML = html;
        }

        function showQuestion(index) {
            var cards = document.querySelectorAll('.question-card');
            for (var i = 0; i < cards.length; i++) {
                if (i === index) {
                    cards[i].classList.add('active');
                } else {
                    cards[i].classList.remove('active');
                }
            }

            if (answers[index] !== null) {
                var card = cards[index];
                var btns = card.querySelectorAll('.option-btn');
                for (var i = 0; i < btns.length; i++) {
                    if (i === answers[index]) {
                        btns[i].classList.add('selected');
                    } else {
                        btns[i].classList.remove('selected');
                    }
                }
            }

            var progress = ((index + 1) / 20) * 100;
            document.getElementById('progressFill').style.width = progress + '%';
            document.getElementById('progressText').textContent = '第 ' + (index + 1) + ' / 20 题';

            document.getElementById('prevBtn').disabled = (index === 0);
            document.getElementById('nextBtn').disabled = (answers[index] === null);
            document.getElementById('nextBtn').textContent = (index === 19) ? '查看结果' : '下一题';

            currentQuestion = index;
        }

        function selectOption(questionIndex, score, btn) {
            answers[questionIndex] = score;

            var card = btn.closest('.question-card');
            var allBtns = card.querySelectorAll('.option-btn');
            for (var i = 0; i < allBtns.length; i++) {
                allBtns[i].classList.remove('selected');
            }
            btn.classList.add('selected');

            document.getElementById('nextBtn').disabled = false;

            setTimeout(function() {
                if (questionIndex < 19) {
                    showQuestion(questionIndex + 1);
                }
            }, 300);
        }

        function prevQuestion() {
            if (currentQuestion > 0) {
                showQuestion(currentQuestion - 1);
            }
        }

        function nextQuestion() {
            if (currentQuestion < 19) {
                showQuestion(currentQuestion + 1);
            } else {
                showResult();
            }
        }

        function showResult() {
            document.getElementById('quizContainer').style.display = 'none';
            document.getElementById('progressContainer').style.display = 'none';

            var totalScore = 0;
            for (var i = 0; i < answers.length; i++) {
                totalScore += answers[i];
            }

            var resultKey;
            if (totalScore <= 19) resultKey = 'low';
            else if (totalScore <= 39) resultKey = 'mild';
            else if (totalScore <= 59) resultKey = 'moderate';
            else resultKey = 'severe';

            var result = results[resultKey];

            var dimensionScores = {};
            for (var name in dimensions) {
                var dim = dimensions[name];
                var score = 0;
                for (var i = 0; i < dim.questions.length; i++) {
                    score += answers[dim.questions[i] - 1];
                }
                var percent = Math.round((score / dim.max) * 100);
                dimensionScores[name] = { score: score, percent: percent, max: dim.max, icon: dim.icon };
            }

            var sortedDims = Object.keys(dimensionScores).sort(function(a, b) {
                return dimensionScores[b].percent - dimensionScores[a].percent;
            });

            var highDims = [];
            for (var i = 0; i < sortedDims.length; i++) {
                if (dimensionScores[sortedDims[i]].percent >= 60 && highDims.length < 2) {
                    highDims.push(sortedDims[i]);
                }
            }
            var topDims = highDims.length > 0 ? highDims : [sortedDims[0]];

            var warnings = [];
            if (answers[5] >= 1) warnings.push("你曾使用药物或酒精帮助入睡。建议记录使用频率，不要自行加量；若经常或总是使用，请咨询医生或药师。");
            if (answers[5] >= 2) warnings.push("建议尽快与医生讨论助眠方式，尤其是酒精助眠。");
            if (answers[15] >= 3) warnings.push("睡眠已明显影响情绪，建议关注焦虑、抑郁和压力状态，必要时寻求心理或医疗支持。");
            if (answers[19] >= 3) warnings.push("你对睡眠总体不满意，建议系统调整，而不是只靠早点睡。");
            if (answers[13] >= 3) warnings.push("整夜睡不踏实频繁出现，建议排查环境、呼吸暂停、焦虑等因素。");

            for (var i = 0; i < answers.length; i++) {
                if (answers[i] === 4) {
                    warnings.push("Q" + (i + 1) + "「" + questions[i].text + "」是你的重点困扰，建议重点关注。");
                }
            }

            var dimsHTML = '';
            for (var name in dimensionScores) {
                var d = dimensionScores[name];
                var levelClass = d.percent >= 60 ? 'dimension-high' : (d.percent >= 40 ? 'dimension-mid' : 'dimension-low');
                dimsHTML += '<div class="dimension-bar ' + levelClass + '">';
                dimsHTML += '<div class="dimension-label"><span>' + d.icon + ' ' + name + '</span><span>' + d.score + '/' + d.max + ' (' + d.percent + '%)</span></div>';
                dimsHTML += '<div class="dimension-track"><div class="dimension-fill" style="width: ' + d.percent + '%"></div></div>';
                dimsHTML += '</div>';
            }

            var tipsHTML = '';
            for (var i = 0; i < topDims.length; i++) {
                var dimName = topDims[i];
                var dimData = dimensionScores[dimName];
                tipsHTML += '<div class="result-section">';
                tipsHTML += '<h3>' + dimData.icon + ' ' + dimName + '</h3>';
                tipsHTML += '<p>' + dimensionTips[dimName] + '</p>';
                tipsHTML += '</div>';
            }

            var warningsHTML = '';
            if (warnings.length > 0) {
                warningsHTML += '<div class="result-section"><h3>⚠️ 特别警示</h3>';
                for (var i = 0; i < warnings.length; i++) {
                    warningsHTML += '<div class="warning-box"><p>' + warnings[i] + '</p></div>';
                }
                warningsHTML += '</div>';
            }

            var suggestionsHTML = '';
            for (var i = 0; i < result.suggestions.length; i++) {
                suggestionsHTML += '<li>' + result.suggestions[i] + '</li>';
            }

            var actionsHTML = '';
            for (var i = 0; i < actionPlan.length; i++) {
                actionsHTML += '<div class="action-item">';
                actionsHTML += '<span class="action-day">' + actionPlan[i].day + '</span>';
                actionsHTML += '<span class="action-text">' + actionPlan[i].text + '</span>';
                actionsHTML += '</div>';
            }

            var resultHTML = '';
            resultHTML += '<div class="result-header">';
            resultHTML += '<div class="result-score">' + totalScore + '</div>';
            resultHTML += '<div class="result-level">' + result.level + '</div>';
            resultHTML += '<div class="result-title">' + result.title + '</div>';
            resultHTML += '</div>';

            resultHTML += '<div class="result-section"><h3>📊 综合分析</h3><p>' + result.analysis + '</p></div>';
            resultHTML += '<div class="result-section"><h3>💡 深度解读</h3><p>' + result.explanation + '</p></div>';
            resultHTML += '<div class="result-section"><h3>📈 维度分析</h3>' + dimsHTML + '</div>';
            resultHTML += tipsHTML;
            resultHTML += warningsHTML;
            resultHTML += '<div class="result-section"><h3>✅ 改善建议</h3><ul class="suggestions-list">' + suggestionsHTML + '</ul></div>';
            resultHTML += '<div class="action-plan"><h3>📅 7天行动计划</h3>' + actionsHTML + '</div>';
            resultHTML += '<div class="disclaimer"><strong>免责声明</strong><br>本测试仅用于健康教育和自我观察，不构成医学诊断，也不能替代睡眠门诊、精神心理科或全科医生的评估。若睡眠问题持续超过1个月、明显影响白天工作学习情绪，或存在药物/酒精助眠、整夜不踏实等情况，建议尽快就医。</div>';
            resultHTML += '<button class="restart-btn" onclick="restart()">重新测试</button>';

            document.getElementById('resultContainer').innerHTML = resultHTML;
            document.getElementById('resultContainer').classList.add('active');

            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        function restart() {
            currentQuestion = 0;
            answers = new Array(20).fill(null);
            document.getElementById('resultContainer').classList.remove('active');
            document.getElementById('resultContainer').innerHTML = '';
            document.getElementById('startPage').style.display = 'block';
            window.scrollTo({ top: 0, behavior: 'smooth' });
        }

        document.addEventListener('keydown', function(e) {
            if (document.getElementById('quizContainer').style.display === 'none') return;

            if (e.key === 'ArrowLeft' && currentQuestion > 0) {
                prevQuestion();
            } else if (e.key === 'ArrowRight' && answers[currentQuestion] !== null) {
                nextQuestion();
            } else if (['1', '2', '3', '4', '5'].indexOf(e.key) !== -1) {
                var idx = parseInt(e.key) - 1;
                var cards = document.querySelectorAll('.question-card');
                var btns = cards[currentQuestion].querySelectorAll('.option-btn');
                if (btns[idx]) btns[idx].click();
            }
        });

        init();
    </script>
</body>
</html>
