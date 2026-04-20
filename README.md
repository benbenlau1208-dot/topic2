<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>深度聊天话题</title>
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <style>
        body {
            font-family: system-ui, sans-serif;
            text-align: center;
            padding: 2rem;
            background: #f0f7ff;
        }
        .card {
            background: white;
            border-radius: 2rem;
            padding: 2rem;
            max-width: 500px;
            margin: 0 auto;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
        }
        h1 {
            font-size: 1.5rem;
            color: #1e3c72;
        }
        .topic {
            font-size: 1.6rem;
            font-weight: bold;
            margin: 2rem 0;
            color: #0a2b44;
            line-height: 1.4;
        }
        button {
            background: #1e3c72;
            color: white;
            border: none;
            padding: 0.8rem 1.5rem;
            border-radius: 3rem;
            font-size: 1rem;
            cursor: pointer;
        }
        button:active {
            background: #0f2b4f;
        }
        .hint {
            margin-top: 2rem;
            font-size: 0.8rem;
            color: gray;
        }
    </style>
</head>
<body>
<div class="card">
    <h1>💬 今天聊什么？</h1>
    <div class="topic" id="topicDisplay">加载中…</div>
    <button onclick="showRandomTopic()">🔄 换一个话题</button>
    <div class="hint">每次碰 NFC 或点按钮，都会随机出现新话题</div>
</div>

<script>
    // 话题列表（共30个，按你提供的顺序）
    const topicList = [
        "與我們分享您認為永遠不會忘記的一天。快樂，傷痛，興奮，亦可以。",
        "你在中學做的最有趣的活動是什麼？",
        "你的性格由細到大有轉變嗎？",
        "說出一首每次聽都會讓你哭的歌？",
        "你是寧願事業上非常成功，私生活還可以忍受卻平淡無奇？還是相反？",
        "你認為人們在看你時會自動對你有什麼第一印象？",
        "你是否覺得很難說“不”，以至於你經常做你不想做的事？如果是這樣，為什麼？",
        "你遇到過的最大的麻煩是什麼？",
        "問你旁邊的人，他們認為你應該改變的一個習慣是什麼？",
        "有一位老師曾經改變過你的人生嗎？",
        "有什麼東西你一直很想放下卻又未做到？",
        "你想要孩子嗎？為什麼或者為什麼不？",
        "什麼書、電影或文章對你影響最大？",
        "你在工作中遇到的最尷尬的事情是什麼？",
        "你認識的最好的傾聽者是誰？每當你難過需要找人傾訴時，你會去找誰？",
        "家人為你做過的最好的事是什麼？",
        "分享一個你很沮喪但朋友能夠很好地安慰你的經歷嗎？他/她做了什麼讓你感覺更好？",
        "你上一次完全專注在某件事上是什麼時候？",
        "你有沒有遇到過讓你令人十分開心的陌生人？",
        "你從父母那裡繼承的最好及最壞的特質是什麼？",
        "和誰在一起、在哪裡或什麼讓你最快樂？",
        "你認為自己內向還是外向的人？",
        "如果你能改變成長過程中的一件事，會是哪一件？",
        "你什麼時候覺得自己的生活過得很充實？你什麼時候覺得自己不是？",
        "你喜歡現在的工作嗎？",
        "你覺得自己最像父母中的哪一位，為什麼？",
        "你最奇怪的地方是什麼？",
        "你最喜歡的童年記憶是什麼？",
        "你最喜歡什麼電視劇/卡通？為什麼？",
        "你生命中最美好的事情是什麼？"
    ];

    function getRandomTopic() {
        const randomIndex = Math.floor(Math.random() * topicList.length);
        return topicList[randomIndex];
    }

    function showRandomTopic() {
        document.getElementById("topicDisplay").innerText = getRandomTopic();
    }

    // 页面加载时自动随机显示一个话题
    showRandomTopic();
</script>
</body>
</html>
