<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>GUO ZHENYU | 2026 PORTFOLIO</title>
    <style>
        :root {
            --black: #000000;
            --neon-green: #CCFF00;
            --neon-purple: #A333FF;
            --white: #FFFFFF;
            --gray: #444444;
            --grid-line: rgba(204, 255, 0, 0.08);
        }

        * { margin: 0; padding: 0; box-sizing: border-box; scroll-behavior: smooth; }
        body {
            background-color: var(--black);
            color: var(--white);
            font-family: 'Inter', 'PingFang SC', sans-serif;
            overflow-x: hidden;
        }

        /* 50px 理性背景网格 */
        body::before {
            content: "";
            position: fixed;
            top: 0; left: 0; width: 100%; height: 100%;
            background-image: linear-gradient(var(--grid-line) 1px, transparent 1px),
                              linear-gradient(90deg, var(--grid-line) 1px, transparent 1px);
            background-size: 50px 50px;
            z-index: -1;
        }

        nav {
            position: fixed;
            top: 0; width: 100%;
            padding: 1.5rem 5%;
            display: flex;
            justify-content: space-between;
            z-index: 1000;
            background: rgba(0,0,0,0.8);
            backdrop-filter: blur(10px);
        }

        .nav-links a {
            color: var(--white);
            text-decoration: none;
            margin-left: 2rem;
            font-size: 0.8rem;
            letter-spacing: 2px;
            text-transform: uppercase;
        }

        /* 首页内容 */
        .hero { height: 100vh; display: flex; justify-content: center; align-items: center; position: relative; overflow: hidden; }
        #text-rain-container { position: absolute; top: 0; left: 0; width: 100%; height: 100%; pointer-events: none; z-index: 1; }
        .falling-text { position: absolute; top: -100px; font-weight: 900; text-transform: uppercase; white-space: nowrap; color: var(--neon-green); opacity: 0.2; animation: fall linear infinite; }
        @keyframes fall { to { transform: translateY(110vh); } }

        .hero h1 {
            font-size: 18vw; font-weight: 900; -webkit-text-stroke: 2px var(--white); color: transparent;
            transition: 0.5s; cursor: pointer; z-index: 10;
        }
        .hero h1:hover { color: var(--white); -webkit-text-stroke: 0px; text-shadow: 10px 10px var(--neon-purple); }

        .section { padding: 120px 10%; border-top: 1px solid #1a1a1a; }
        .section-title { color: var(--neon-green); font-size: 2.5rem; margin-bottom: 3rem; text-transform: uppercase; font-weight: 900; }
        
        .about-content { font-size: 1.4rem; line-height: 1.8; color: var(--white); max-width: 1100px; font-weight: 500; text-align: justify; }
        .experience-box { font-size: 1.1rem; line-height: 2.2; color: #ccc; max-width: 1000px; white-space: pre-wrap; }

        /* 获奖情况双栏布局 */
        .awards-grid { column-count: 2; column-gap: 50px; font-size: 0.95rem; color: #eee; line-height: 2.2; }
        .award-line { margin-bottom: 10px; break-inside: avoid; border-bottom: 1px solid #111; padding-bottom: 5px; }

        .work-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 20px; }
        .work-card {
            height: 350px; position: relative; border: 1px solid #333; overflow: hidden;
            display: flex; align-items: center; justify-content: center; text-decoration: none;
            background-size: cover; background-position: center; transition: 0.4s; cursor: pointer;
        }
        .work-card::before { content: ""; position: absolute; top:0; left:0; width:100%; height:100%; background: rgba(0,0,0,0.7); transition: 0.3s; z-index: 1; }
        .work-card:hover::before { background: rgba(163, 51, 255, 0.3); }
        .work-card:hover { border-color: var(--neon-green); transform: translateY(-10px); }
        .work-card span { position: relative; z-index: 2; color: white; font-size: 1.8rem; font-weight: 900; text-align: center; }

        /* 详情弹窗 */
        #detail-popup {
            display: none; position: fixed; top:0; left:0; width:100%; height:100%;
            background: var(--black); z-index: 2000; padding: 5%; overflow-y: auto;
        }
        .close-btn { position: fixed; top: 40px; right: 40px; font-size: 3rem; color: var(--neon-green); cursor: pointer; z-index: 2100; }
        
        .project-header { border-bottom: 1px solid #333; padding-bottom: 20px; margin-bottom: 60px; }
        .project-section { margin-bottom: 100px; border-left: 4px solid var(--neon-green); padding-left: 30px; }
        .sub-title { color: var(--neon-purple); font-size: 1.8rem; margin-bottom: 25px; text-transform: uppercase; letter-spacing: 2px; }
        
        .gallery-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 30px; }
        .gallery-grid img { width: 100%; border: 1px solid #222; background: #080808; }
        .gallery-grid img:hover { border-color: var(--neon-green); }
        
        video { width: 100%; border: 1px solid #333; margin-top: 15px; background: #000; }
        .single-img { width: 100%; border: 1px solid #222; margin-top: 10px; }

        footer { padding: 80px 10%; border-top: 1px solid #222; display: flex; justify-content: space-between; align-items: flex-end; }
        .copyright { text-align: right; color: #444; font-size: 0.8rem; }

        @media (max-width: 768px) {
            .work-grid, .gallery-grid { grid-template-columns: 1fr; }
            .hero h1 { font-size: 25vw; }
            .awards-grid { column-count: 1; }
        }
    </style>
</head>
<body>

    <nav>
        <div style="font-weight: 900;">GUO ZHENYU © 2026</div>
        <div class="nav-links">
            <a href="#about-me">关于我</a>
            <a href="#about">经历</a>
            <a href="#awards">荣誉</a>
            <a href="#works">作品集</a>
        </div>
    </nav>

    <section class="hero">
        <div id="text-rain-container"></div>
        <div class="hero-main">
            <h1>作品集</h1>
            <p style="letter-spacing: 15px; color: var(--gray); margin-top: 20px;">PORTFOLIO 2026</p>
        </div>
    </section>

    <section id="about-me" class="section">
        <h2 class="section-title">About Me</h2>
        <div class="about-content">我是郭贞妤，一个通过美术统考进入艺术殿堂的视觉传达设计专业数字媒体艺术方向的2026届毕业生。在设计中释放疯狂的想象力，在思维中坚守理性的逻辑，拥有扎实的美术基本功与跨维度软件操控能力。同时性格沉稳，善于倾听，易于沟通，做事有规划，适应性强，想象力丰富，有一定的创新性，敢于尝试不同风格的设计，喜欢直面问题沟通解决，拥有丰富的设计经验，扎实的手绘功底，可以快速适应市场设计新趋势。对新事物会有很高的好奇心，愿意付出时间学习成长。</div>
    </section>

    <section id="about" class="section">
        <h2 class="section-title">Campus Experience</h2>
        <div class="experience-box">大一担任艺术设计学院与大学生创业与职业发展协会的融媒体部员，培养了本人优秀的摄影技巧以及与人沟通的能力。
大二担任大学生创业与职业发展协会融媒体部副部长，培养了本人与人的沟通能力和领导能力。在此期间因部门需要经营抖音以及公众号，也培养了本人一些新媒体运营技术以及发现热点的能力。
大三参与并组织参加大创赛，现已进入尾声。
已学习并掌握的课程包括设计构成、色彩、素描、图像编辑、版式设计、文案设计、文字设计、交互设计、视频调色与特效、信息可视化设计、用户界面设计、数字插画设计、动态图形设计、分镜头脚本设计等等，学会并掌握了各类软件。
在校外兼职当过花艺师、甜点师和画室助教，在培养我审美和设计能力的同时教会了我一些运营逻辑和人情世故。
现在正在完成一个视觉小说类游戏的毕业设计</div>
    </section>

    <section id="awards" class="section" style="background: #050505;">
        <h2 class="section-title">Honors & Awards</h2>
        <div class="awards-grid">
            <div class="award-line">2023年11月获2022-2023学年“三好学生“</div>
            <div class="award-line">2023年11月获2022-2023学年国家励志奖学金</div>
            <div class="award-line">2025年获2024-2025学年国家励志奖学金</div>
            <div class="award-line">2024年4月30日获江苏理工学院2023-2024学年第一学期一等奖学金</div>
            <div class="award-line">2023年4月20日获江苏理工学院2022-2023学年第一学期二等奖学金</div>
            <div class="award-line">2023年4月20日获江苏理工学院2022-2023学年第二学期二等奖学金</div>
            <div class="award-line">2025年4月16日获江苏理工学院2024-2025学年第一学期三等奖学金</div>
            <div class="award-line">2025年6月主持国家级大学生创新创业训练计划项目结项证书一次、参与一次</div>
            <div class="award-line">2023年6月获“躬身常送雪中炭，国施惠政育栋梁”海报设计一等奖</div>
            <div class="award-line">2025年4月18日获第四届印迹乡村创意设计大赛AIGC设计专项竞赛优秀奖</div>
            <div class="award-line">2025年5月获米兰设计周中国高校设计学科师生优秀作品展省赛三等奖</div>
            <div class="award-line">2025年7月获中国大学生广告艺术节学院奖二等奖</div>
            <div class="award-line">2025年8月25日获中国好创意暨全国数字艺术设计大赛省赛优秀奖</div>
            <div class="award-line">2025年9月江苏理工学院第二届大学生网络文化节</div>
            <div class="award-line">2023年12月获创意星球学院奖三金西瓜霜优秀奖</div>
            <div class="award-line">2023年12月获创意星球学院奖鲁南制药——晓平入围奖</div>
            <div class="award-line">2024年11月获《我的阿勒泰》电子海报设计比赛二等奖</div>
            <div class="award-line">2023年6月获艺术设计学院心里涂鸦大赛三等奖</div>
            <div class="award-line">2024年3月15日获《三体》电子海报设计比赛三等奖</div>
            <div class="award-line">2025年6月2日获“资助育人 筑梦前行”海报三等奖</div>
            <div class="award-line">2024年6月获《浮生六记》电子海报设计比赛三等奖</div>
            <div class="award-line">2023年9月获新生志愿者活动优秀志愿者</div>
            <div class="award-line">2023年10月获“益起行<br>我为家乡发展建言献策”优秀志愿者</div>
            <div class="award-line">2023年10月获秋季双选会优秀志愿者</div>
            <div class="award-line">2023年11月获“告白祖国<br>百米墙绘“优秀志愿者</div>
            <div class="award-line">2023年3月获双选会“优秀志愿者”</div>
            <div class="award-line">2023年6月获“荆川幸福里彩绘”优秀志愿者“</div>
            <div class="award-line">2024年4月获2024年春季双选会”优秀志愿者“</div>
            <div class="award-line">2024年5月获2024年单招考试”优秀志愿者“</div>
            <div class="award-line">2024年6月获2024年大学生核心就业能力培训”优秀志愿者“</div>
        </div>
    </section>

    <section id="works" class="section">
        <h2 class="section-title">Selected Works</h2>
        <div class="work-grid">
            <div class="work-card" onclick="openDetail('插画')"><span>插画</span></div>
            <div class="work-card" onclick="openDetail('视频')"><span>视频</span></div>
            <div class="work-card" onclick="openDetail('UI/UX')" style="background-image: url('https://raw.githubusercontent.com/yj3131311-cpu/-/a9dee74f3545b9fe96211ba282b010e8e102b750/UI/xunji/huaban1%20(1).png')"><span>UI/UX</span></div>
            <div class="work-card" onclick="openDetail('特效')"><span>特效</span></div>
            <div class="work-card" onclick="openDetail('展板设计')"><span>展板设计</span></div>
            <div class="work-card" onclick="openDetail('其他')"><span>其他</span></div>
        </div>
    </section>

    <div id="detail-popup">
        <span class="close-btn" onclick="closeDetail()">×</span>
        <div id="detail-content-area"></div>
    </div>

    <footer>
        <div class="contact-text">
            <h4>CONTACT</h4>
            <p>电话：19850209173</p>
            <p>邮箱：19850209173@163.com</p>
        </div>
        <div class="copyright">
            <p>GUO ZHENYU STUDIO © 2026</p>
        </div>
    </footer>

    <script>
        const baseRaw = "https://raw.githubusercontent.com/yj3131311-cpu/-/a9dee74f3545b9fe96211ba282b010e8e102b750/";

        function openDetail(type) {
            const area = document.getElementById('detail-content-area');
            let content = `<div class="project-header"><h1 style="font-size:3.5rem; color:var(--neon-green)">${type}</h1></div>`;

            if (type === 'UI/UX') {
                content += `
                    <div class="project-section"><div class="sub-title">01 / 寻迹</div><div class="gallery-grid"><img src="${baseRaw}UI/xunji/huaban1%20(1).png"><img src="${baseRaw}UI/xunji/huaban1%20(2).png"></div><video controls><source src="${baseRaw}UI/xunji/ship.mp4" type="video/mp4"></video></div>
                    <div class="project-section"><div class="sub-title">02 / 次元信箱网页端</div><div class="gallery-grid"><img src="${baseRaw}UI/ciyuanxxiang/zhan1%20(1).png"><img src="${baseRaw}UI/ciyuanxxiang/zhan2%20(2).png"><img src="${baseRaw}UI/ciyuanxxiang/zhan3%20(1).jpg"><img src="${baseRaw}UI/ciyuanxxiang/zhan4%20(3).png"></div></div>
                    <div class="project-section"><div class="sub-title">03 / 江理工</div><div class="gallery-grid"><img src="${baseRaw}UI/jiangligong/zhan1.png"><img src="${baseRaw}UI/jiangligong/zhan2.png"><img src="${baseRaw}UI/jiangligong/zhan3.jpg"><img src="${baseRaw}UI/jiangligong/zhan4.png"><img src="${baseRaw}UI/jiangligong/zhan5.png"></div></div>
                    <div class="project-section"><div class="sub-title">04 / 斑斑</div><div class="gallery-grid"><img src="${baseRaw}UI/banban/1.png"><img src="${baseRaw}UI/banban/2.png"><img src="${baseRaw}UI/banban/3.png"><img src="${baseRaw}UI/banban/4.png"><img src="${baseRaw}UI/banban/5.png"></div></div>
                `;
            } 
            else if (type === '视频') {
                const vids = ["1.mp4", "2_x264_x264_x264.mp4", "3.mp4", "4.mp4"];
                vids.forEach((v, i) => {
                    content += `<div class="project-section"><div class="sub-title">Video 0${i+1}</div><video controls><source src="${baseRaw}ship/${v}" type="video/mp4"></video></div>`;
                });
            }
            else if (type === '展板设计') {
                content += `
                    <div class="project-section"><div class="sub-title">01 / 上海牌咖啡</div><div class="gallery-grid"><img src="${baseRaw}zhanban/IP/shanghai%201.png"><img src="${baseRaw}zhanban/IP/shanghai%202.png"><img src="${baseRaw}zhanban/IP/shanghai%203.png"><img src="${baseRaw}zhanban/IP/shanghai%204.png"><img src="${baseRaw}zhanban/IP/shanghai%205.png"></div></div>
                    <div class="project-section"><div class="sub-title">02 / 其它展板展示</div><div class="gallery-grid"><img src="${baseRaw}zhanban/zhanban%20(1).png"><img src="${baseRaw}zhanban/zhanban%20(2).png"><img src="${baseRaw}zhanban/zhanban%20(3).jpg"><img src="${baseRaw}zhanban/zhanban%20(4).jpg"><img src="${baseRaw}zhanban/zhanban%20(5).jpg"></div></div>
                `;
            }
            else if (type === '其他') {
                content += `
                    <div class="project-section"><div class="sub-title">H5设计</div><img class="single-img" src="${baseRaw}qita/H5/erweima.png" style="width:300px"><video controls><source src="${baseRaw}qita/H5/ship_x264.mp4" type="video/mp4"></video></div>
                    <div class="project-section"><div class="sub-title">动态影像设计</div><video controls><source src="${baseRaw}qita/dongtaihaibao/piying4.mp4" type="video/mp4"></video><video controls><source src="${baseRaw}qita/dongtaihaibao/qingleheru3.avi" type="video/x-msvideo"></video><video controls><source src="${baseRaw}qita/dongtaihaibao/sansu1.mp4" type="video/mp4"></video><img class="single-img" src="${baseRaw}qita/dongtaihaibao/sansu2.jpg"></div>
                    <div class="project-section"><div class="sub-title">海报设计 (GIF & Static)</div><div class="gallery-grid"><img src="${baseRaw}qita/haibao/haib%20(1).gif"><img src="${baseRaw}qita/haibao/haib%20(2).gif"><img src="${baseRaw}qita/haibao/haib%20(3).gif"><img src="${baseRaw}qita/haibao/haib%20(1).jpg"><img src="${baseRaw}qita/haibao/haib%20(2).jpg"><img src="${baseRaw}qita/haibao/haib%20(3).jpg"></div></div>
                    <div class="project-section"><div class="sub-title">信息可视化设计</div><div class="gallery-grid"><img src="${baseRaw}qita/xxikeshihua/wuding%201.jpg"><img src="${baseRaw}qita/xxikeshihua/wuding%202.jpg"><img src="${baseRaw}qita/xxikeshihua/wuding%203.jpg"><img src="${baseRaw}qita/xxikeshihua/wuding%204.jpg"></div></div>
                    <div class="project-section"><div class="sub-title">字体设计</div><div class="gallery-grid">${[1,2,3,4,5,6,7].map(i => `<img src="${baseRaw}qita/ziti/zitisheji%20(${i}).jpg">`).join('')}</div></div>
                    <div class="project-section"><div class="sub-title">校徽设计</div><img class="single-img" src="${baseRaw}qita/xiaohui.png" style="max-width:600px"></div>
                `;
            }
            else if (type === '特效') {
                content += `
                    <div class="project-section">
                        <div class="sub-title">建模与特效展示</div>
                        <div class="gallery-grid">
                            <img src="${baseRaw}jianmo/1.png"><img src="${baseRaw}jianmo/3.png">
                            <img src="${baseRaw}jianmo/4.png"><img src="${baseRaw}jianmo/5.png">
                            <img src="${baseRaw}jianmo/6.png"><img src="${baseRaw}jianmo/7.png">
                            <img src="${baseRaw}jianmo/8.jpg"><img src="${baseRaw}jianmo/9.png">
                        </div>
                        <video controls style="margin-top:30px"><source src="${baseRaw}jianmo/10.mp4" type="video/mp4"></video>
                        <video controls><source src="${baseRaw}jianmo/11.mp4" type="video/mp4"></video>
                    </div>
                `;
            }
            else if (type === '插画') {
                content += `
                    <div class="project-section">
                        <div class="sub-title">Illustration Gallery</div>
                        <div class="gallery-grid">
                            ${[1,2,3].map(i => `<img src="${baseRaw}chahua/${i}.png">`).join('')}
                            <img src="${baseRaw}chahua/4.jpg">
                            <img src="${baseRaw}chahua/5.png">
                            <img src="${baseRaw}chahua/6.png">
                            ${[7,8,9,10,11,12,13,14,15,16,17,18].map(i => `<img src="${baseRaw}chahua/${i}.jpg">`).join('')}
                        </div>
                    </div>
                `;
            }

            area.innerHTML = content;
            document.getElementById('detail-popup').style.display = 'block';
            document.body.style.overflow = 'hidden';
            document.getElementById('detail-popup').scrollTop = 0;
        }

        function closeDetail() {
            document.getElementById('detail-popup').style.display = 'none';
            document.body.style.overflow = 'auto';
        }

        // 文字雨动画
        const words = ["UX/UI", "MOTION", "POSTER", "H5", "LOGO", "3D", "2026", "PORTFOLIO"];
        setInterval(() => {
            const el = document.createElement('div');
            el.className = 'falling-text';
            el.innerText = words[Math.floor(Math.random()*words.length)];
            el.style.left = Math.random()*100 + '%';
            el.style.animationDuration = (Math.random()*5 + 5) + 's';
            document.getElementById('text-rain-container').appendChild(el);
            setTimeout(() => el.remove(), 10000);
        }, 400);
    </script>
</body>
</html>
