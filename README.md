<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Local Part-Time Jobs</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Arial, sans-serif;
    background: #f1f3f6;
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}

.container {
    width: 100%;
    max-width: 420px;
    background: #ffffff;
    border-radius: 16px;
    padding: 26px 24px;
    box-shadow: 0 12px 35px rgba(0,0,0,0.12);
    text-align: center;
}

/* BRAND */
.logo {
    font-size: 22px;
    font-weight: 800;
    color: #ff7a00;
    margin-bottom: 18px;
}

/* JOB CARD */
.job-card {
    background: #f9fafb;
    border-radius: 14px;
    padding: 22px 16px;
    margin-bottom: 22px;
}

.icons {
    font-size: 42px;
    margin-bottom: 10px;
}

.job-title {
    font-size: 19px;
    font-weight: 700;
    color: #111827;
}

.salary {
    font-size: 17px;
    font-weight: 600;
    color: #2563eb;
    margin-top: 6px;
}

/* QUESTION */
.question {
    font-size: 17px;
    font-weight: 600;
    margin: 20px 0 16px;
    color: #1f2937;
}

/* BUTTON WRAPPER (KEY FIX) */
.btn-wrap {
    width: 100%;
    margin-bottom: 14px;
}

/* BUTTON */
.btn {
    width: 100%;
    padding: 16px 0;
    background: #59b40f;
    color: #ffffff;
    text-decoration: none;
    font-size: 17px;
    font-weight: 700;
    border-radius: 12px;
    display: block;
    text-align: center;
    position: relative;
    transition: transform 0.25s ease, box-shadow 0.25s ease, background 0.25s ease;
}

/* HOVER */
.btn:hover {
    background: #4aa10c;
    transform: translateY(-2px);
    box-shadow: 0 8px 22px rgba(89,180,15,0.45);
}

/* SAFE GLOW (NO SHIFT) */
.btn-wrap::after {
    content: "";
    position: absolute;
    inset: 0;
    border-radius: 12px;
    animation: glow 2.6s infinite;
    pointer-events: none;
}

@keyframes glow {
    0% { box-shadow: 0 0 0 rgba(89,180,15,0); }
    50% { box-shadow: 0 0 18px rgba(89,180,15,0.45); }
    100% { box-shadow: 0 0 0 rgba(89,180,15,0); }
}

/* FOOTER */
.footer {
    margin-top: 18px;
    font-size: 12px;
    color: #6b7280;
    line-height: 1.5;
}
</style>
</head>

<body>

<div class="container">
    <div class="logo">DailyJobsExplorer</div>

    <div class="job-card">
        <div class="icons">🖥️ ⏱️</div>
        <div class="job-title">Local Part-Time Jobs Available</div>
        <div class="salary">$16 – $36 per hour*</div>
    </div>

    <div class="question">When can you start working?</div>

    <div class="btn-wrap">
        <a class="btn" href="https://www.af9m8trk.com/GEG119S3/QLQ11Y4B/">Start Immediately</a>
    </div>

    <div class="btn-wrap">
        <a class="btn" href="https://www.af9m8trk.com/GEG119S3/QLQ11Y4B/">Within 30 Days</a>
    </div>

    <div class="btn-wrap">
        <a class="btn" href="https://www.af9m8trk.com/GEG119S3/QLQ11Y4B/">Just Exploring</a>
    </div>

    <div class="footer">
        This website is a job discovery platform and is not affiliated with any specific employer.
        Job availability and earnings may vary by location.
    </div>
</div>

</body>
</html>
