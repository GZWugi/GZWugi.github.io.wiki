Welcome to the github.io wiki!
html
   <!DOCTYPE html>
   <html>
   <head>
       <meta charset="UTF-8">
       <meta name="viewport" content="width=device-width, initial-scale=1.0">
       <title>2025水轮值日查询</title>
       <style>
           body { 
               font-family: -apple-system, sans-serif; 
               text-align: center; 
               padding: 20px; 
               background: #f0f0f0;
           }
           .container {
               background: white;
               border-radius: 15px;
               padding: 30px;
               margin: 20px;
               box-shadow: 0 2px 10px rgba(0,0,0,0.1);
           }
           h2 { color: #07c160; }
           #result { font-size: 20px; margin: 20px 0; }
       </style>
   </head>
   <body>
       <div class="container">
           <h2>2025年水轮值日查询</h2>
           <div id="result">加载中...</div>
       </div>
       <script>
           function getDutyTeam() {
               const today = new Date();
               const year = today.getFullYear();
               if (year !== 2025) {
                   document.getElementById("result").innerHTML = "⚠ 仅支持2025年查询";
                   return;
               }
               const startDate = new Date(2025, 0, 1); // 2025年1月1日
               const dayOfYear = Math.floor((today - startDate) / 86400000) + 1;
               const remainder = (dayOfYear - 1) % 4;
               let team = "渭南庄";
               if (remainder === 0 || remainder === 1) team = "铧咀";
               else if (remainder === 2) team = "上院子";
               document.getElementById("result").innerHTML = `
                   <p>今天是：${today.toLocaleDateString()}</p >
                   <p style="color: #07c160; font-weight: bold;">水轮值日小组是：${team}</p >
               `;
           }
           window.onload = getDutyTeam;
       </script>
   </body>
   </html>