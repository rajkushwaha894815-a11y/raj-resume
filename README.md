<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Raj | Resume</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: Arial, Helvetica, sans-serif;
        }

        body {
            background: #eaf2f8;
            color: #263238;
            padding: 30px;
        }

        .resume {
            max-width: 950px;
            margin: auto;
            background: #ffffff;
            display: grid;
            grid-template-columns: 30% 70%;
            box-shadow: 0 10px 30px rgba(0, 0, 0, 0.12);
            border-radius: 12px;
            overflow: hidden;
        }

        /* LEFT SIDEBAR */
        .sidebar {
            background: linear-gradient(180deg, #063970, #087e8b);
            color: white;
            padding: 35px 25px;
        }

        .profile {
            text-align: center;
            margin-bottom: 35px;
        }

        .profile-circle {
            width: 110px;
            height: 110px;
            background: #ffffff;
            color: #063970;
            border-radius: 50%;
            margin: 0 auto 18px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 38px;
            font-weight: bold;
            border: 5px solid rgba(255,255,255,0.3);
        }

        .profile h1 {
            font-size: 27px;
            letter-spacing: 1px;
        }

        .profile p {
            margin-top: 8px;
            color: #d9f4f5;
            font-size: 14px;
        }

        .side-section {
            margin-bottom: 28px;
            padding: 12px;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
        }

        .side-section:hover {
            background: rgba(255, 255, 255, 0.15);
            transform: translateX(6px);
            color: black;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.15);
        }

        .side-section h2 {
            font-size: 15px;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            border-bottom: 2px solid rgba(255,255,255,0.4);
            padding-bottom: 8px;
            margin-bottom: 14px;
        }

        .contact p {
            font-size: 13px;
            margin: 12px 0;
            line-height: 1.5;
        }

        /* MAIN CONTENT */
        .main {
            padding: 40px;
        }

        .section {
            margin-bottom: 30px;
        }

        .section-title {
            color: #063970;
            font-size: 20px;
            text-transform: uppercase;
            letter-spacing: 1px;
            margin-bottom: 15px;
            display: flex;
            align-items: center;
            gap: 10px;
        }

        .section-title::after {
            content: "";
            height: 3px;
            width: 55px;
            background: #0aa6a6;
            display: inline-block;
        }

        .about {
            color: #53656d;
            line-height: 1.7;
            font-size: 14px;
        }

        .education {
            border-left: 4px solid #0aa6a6;
            padding: 15px 20px;
            background: #f4f9fb;
            border-radius: 0 8px 8px 0;
        }

        .education h3 {
            color: #063970;
            font-size: 17px;
            margin-bottom: 6px;
        }

        .education p {
            color: #60747d;
            font-size: 14px;
            line-height: 1.6;
        }

        /* TECHNICAL SKILLS */
        .technical-skills {
            padding: 25px;
            border-radius: 18px;
            background: linear-gradient(135deg, #063970, #087e8b);
            box-shadow: 0 10px 25px rgba(6, 57, 112, 0.25);
            overflow: hidden;
        }

        .technical-skills .section-title {
            color: white;
            margin-bottom: 22px;
        }

        .technical-skills .section-title::after {
            background: #00e5c3;
        }

        .skill-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 15px;
        }

        .skill-card {
            display: flex;
            align-items: center;
            gap: 12px;
            padding: 18px;
            border-radius: 14px;
            background: rgba(255, 255, 255, 0.12);
            border: 1px solid rgba(255, 255, 255, 0.25);
            color: white;
            font-size: 15px;
            font-weight: bold;
            backdrop-filter: blur(8px);
            cursor: pointer;
            transition: all 0.35s ease;
        }

        .skill-icon {
            font-size: 28px;
            transition: transform 0.35s ease;
        }

        .skill-card:hover {
            background: white;
            color: #063970;
            transform: translateY(-7px) scale(1.02);
            box-shadow: 0 12px 25px rgba(0, 0, 0, 0.25);
        }

        .skill-card:hover .skill-icon {
            transform: rotate(10deg) scale(1.2);
        }

        .java:hover {
            border-left: 5px solid #f89820;
        }

        .python:hover {
            border-left: 5px solid #3776ab;
        }

        .c:hover {
            border-left: 5px solid #00599c;
        }

        .cpp:hover {
            border-left: 5px solid #004482;
        }

        .data:hover {
            border-left: 5px solid #00b894;
        }

        .web:hover {
            border-left: 5px solid #e44d26;
        }

        /* CAREER OBJECTIVE */
        .status {
            background: linear-gradient(135deg, #063970, #087e8b);
            color: white;
            padding: 20px;
            border-radius: 10px;
        }

        .status h3 {
            margin-bottom: 8px;
            font-size: 18px;
        }

        .status p {
            line-height: 1.6;
            font-size: 14px;
            color: #e6ffff;
        }

        /* STRENGTHS */
        .strengths {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 10px;
        }

        .strength {
            padding: 12px;
            background: #f7fafb;
            border-radius: 7px;
            color: #455a64;
            font-size: 14px;
        }

        /* PRINT */
        @media print {
            body {
                background: white;
                padding: 0;
            }

            .resume {
                box-shadow: none;
                border-radius: 0;
            }
        }

        /* MOBILE */
        @media (max-width: 700px) {
            body {
                padding: 10px;
            }

            .resume {
                grid-template-columns: 1fr;
            }

            .sidebar {
                text-align: center;
            }

            .main {
                padding: 25px;
            }

            .skill-grid,
            .strengths {
                grid-template-columns: 1fr;
            }
        }

        @media (max-width: 600px) {
            .skill-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>

<body>

<div class="resume">

    <!-- SIDEBAR -->
    <aside class="sidebar">

        <div class="profile">
            <div class="profile-circle">R</div>
            <h1>RAJ</h1>
        </div>

        <div class="side-section contact">
            <p>📍 Kanpur, India</p>
            <p>📞 6392943132</p>
            <p>✉️ rajkushwaha894815@gmail.com</p>
        </div>

        <div class="side-section">
            <h2>Career Status</h2>
            <p style="font-size:14px; line-height:1.6;">
                Fresher seeking an entry-level opportunity in the IT industry.
            </p>
        </div>

    </aside>

    <!-- MAIN CONTENT -->
    <main class="main">

        <section class="section">
            <h2 class="section-title">Profile</h2>

            <p class="about">
                Motivated and enthusiastic BCA student with a strong interest
                in software development and data analysis. Familiar with Java,
                Python, SQL, Power BI, and M.S. Excel, with skills in data
                analysis, data visualization, and problem solving. Eager to
                apply programming and analytical skills to real-world problems.
                A quick learner looking for an entry-level opportunity to gain
                practical experience and contribute to a professional team.
            </p>
        </section>

        <section class="section">
            <h2 class="section-title">Education</h2>

            <div class="education">
                <h3>Bachelor of Computer Applications (2024-2027)</h3>
                <p>
                    <strong>Maharana Pratap Group Of Institutions</strong>
                    <br>
                    Kanpur, India
                </p>
            </div>
        </section>

        <section class="section technical-skills">
            <h2 class="section-title">Technical Skills</h2>

            <div class="skill-grid">

                <div class="skill-card java">
                    <span class="skill-icon">☕</span>
                    <span>Java</span>
                </div>

                <div class="skill-card python">
                    <span class="skill-icon">🐍</span>
                    <span>Python</span>
                </div>

                <div class="skill-card c">
                    <span class="skill-icon">⚙️</span>
                    <span>SQL</span>
                </div>

                <div class="skill-card cpp">
                    <span class="skill-icon">⚙️</span>
                    <span>C++</span>
                </div>

                <div class="skill-card data">
                    <span class="skill-icon">📊</span>
                    <span>M.S. Excel, Word</span>
                </div>

                <div class="skill-card web">
                    <span class="skill-icon">🌐</span>
                    <span>HTML & CSS</span>
                </div>

            </div>
        </section>

        <section class="section">
            <h2 class="section-title">Career Objective</h2>

            <div class="status">
                <h3>Entry-Level IT Opportunity</h3>

                <p>
                    To start my career in the IT industry, continuously improve
                    my technical skills, learn new technologies, and contribute
                    effectively to an organization through dedication,
                    problem-solving, and teamwork.
                </p>
            </div>
        </section>

        <section class="section">
            <h2 class="section-title">Strengths</h2>

            <div class="strengths">
                <div class="strength">💡 Quick Learner</div>
                <div class="strength">🧠 Analytical Thinking</div>
                <div class="strength">🎯 Problem Solving Mindset</div>
                <div class="strength">🤝 Teamwork</div>
                <div class="strength">🚀 Self Motivated</div>
                <div class="strength">📚 Willing to Learn</div>
            </div>
        </section>

        <section class="section">
            <h2 class="section-title">Projects</h2>

            <p class="about">
                Currently developing practical projects to strengthen
                programming and data analysis skills.
            </p>
        </section>

    </main>

</div>

</body>
</html>
