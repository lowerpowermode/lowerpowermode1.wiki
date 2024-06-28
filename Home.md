Welcome to the lowerpowermode1 wiki!
 <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lower Power Mode Quiz</title>
    <style>
        body { font-family: Arial, sans-serif; }
        .container { max-width: 600px; margin: auto; padding: 20px; }
        .question { margin-bottom: 20px; }
        .options { list-style-type: none; padding: 0; }
        .options li { margin-bottom: 10px; }
        button { padding: 10px 20px; font-size: 16px; }
    </style>
</head>
<body>
    <div class="container">
        <h1>Which Character Are You?</h1>
        <form id="quizForm">
            <div class="question">
                <p>1. How do you feel after a long social event?</p>
                <ul class="options">
                    <li><label><input type="radio" name="q1" value="A"> Energized and ready for more!</label></li>
                    <li><label><input type="radio" name="q1" value="B"> Drained and in need of some alone time.</label></li>
                    <li><label><input type="radio" name="q1" value="C"> Neutral, depends on the event.</label></li>
                    <li><label><input type="radio" name="q1" value="D"> Overwhelmed, I need to recover.</label></li>
                </ul>
            </div>
            <div class="question">
                <p>2. When faced with a stressful situation, what is your first reaction?</p>
                <ul class="options">
                    <li><label><input type="radio" name="q2" value="A"> Look for a distraction or something fun to do.</label></li>
                    <li><label><input type="radio" name="q2" value="B"> Withdraw and think deeply about it.</label></li>
                    <li><label><input type="radio" name="q2" value="C"> Try to control the situation and organize everything.</label></li>
                    <li><label><input type="radio" name="q2" value="D"> Seek advice or talk it out with someone.</label></li>
                </ul>
            </div>
            <div class="question">
                <p>3. Which activity sounds most appealing to you on a weekend?</p>
                <ul class="options">
                    <li><label><input type="radio" name="q3" value="A"> Going out with friends and exploring new places.</label></li>
                    <li><label><input type="radio" name="q3" value="B"> Spending time at home with a good book or movie.</label></li>
                    <li><label><input type="radio" name="q3" value="C"> Planning and executing a detailed project.</label></li>
                    <li><label><input type="radio" name="q3" value="D"> Engaging in a creative hobby or exploring nature.</label></li>
                </ul>
            </div>
            <div class="question">
                <p>4. How do you typically handle conflict?</p>
                <ul class="options">
                    <li><label><input type="radio" name="q4" value="A"> Address it head-on and quickly resolve it.</label></li>
                    <li><label><input type="radio" name="q4" value="B"> Avoid it and hope it goes away.</label></li>
                    <li><label><input type="radio" name="q4" value="C"> Analyze it and find a logical solution.</label></li>
                    <li><label><input type="radio" name="q4" value="D"> Discuss it in depth to understand all perspectives.</label></li>
                </ul>
            </div>
            <div class="question">
                <p>5. What is your approach to long-term goals?</p>
                <ul class="options">
                    <li><label><input type="radio" name="q5" value="A"> Set ambitious goals and adapt as needed.</label></li>
                    <li><label><input type="radio" name="q5" value="B"> Take it one step at a time, focusing on immediate tasks.</label></li>
                    <li><label><input type="radio" name="q5" value="C"> Create a detailed plan and follow it strictly.</label></li>
                    <li><label><input type="radio" name="q5" value="D"> Visualize the end result and remain flexible.</label></li>
                </ul>
            </div>
            <div class="question">
                <p>6. Which environment do you thrive in the most?</p>
                <ul class="options">
                    <li><label><input type="radio" name="q6" value="A"> Dynamic and ever-changing.</label></li>
                    <li><label><input type="radio" name="q6" value="B"> Quiet and stable.</label></li>
                    <li><label><input type="radio" name="q6" value="C"> Structured and organized.</label></li>
                    <li><label><input type="radio" name="q6" value="D"> Creative and inspiring.</label></li>
                </ul>
            </div>
            <div class="question">
                <p>7. How do you prefer to relax after a busy day?</p>
                <ul class="options">
                    <li><label><input type="radio" name="q7" value="A"> Socializing and engaging in activities.</label></li>
                    <li><label><input type="radio" name="q7" value="B"> Spending time alone and reflecting.</label></li>
                    <li><label><input type="radio" name="q7" value="C"> Organizing and planning your surroundings.</label></li>
                    <li><label><input type="radio" name="q7" value="D"> Immersing yourself in creative or sensory experiences.</label></li>
                </ul>
            </div>
            <div class="question">
                <p>8. How do you prefer to spend time with friends?</p>
                <ul class="options">
                    <li><label><input type="radio" name="q8" value="A"> In large groups with lots of activities.</label></li>
                    <li><label><input type="radio" name="q8" value="B"> One-on-one or in small, intimate settings.</label></li>
                    <li><label><input type="radio" name="q8" value="C"> In planned and structured gatherings.</label></li>
                    <li><label><input type="radio" name="q8" value="D"> Doing something creative or exploring new ideas together.</label></li>
                </ul>
            </div>
            <div class="question">
                <p>9. What kind of work environment do you prefer?</p>
                <ul class="options">
                    <li><label><input type="radio" name="q9" value="A"> Fast-paced and collaborative.</label></li>
                    <li><label><input type="radio" name="q9" value="B"> Quiet and independent.</label></li>
                    <li><label><input type="radio" name="q9" value="C"> Well-organized and predictable.</label></li>
                    <li><label><input type="radio" name="q9" value="D"> Flexible and creative.</label></li>
                </ul>
            </div>
            <div class="question">
                <p>10. How do you respond to unexpected changes?</p>
                <ul class="options">
                    <li><label><input type="radio" name="q10" value="A"> Embrace them as new opportunities.</label></li>
                    <li><label><input type="radio" name="q10" value="B"> Feel stressed and need time to adjust.</label></li>
                    <li><label><input type="radio" name="q10" value="C"> Try to regain control and reorganize.</label></li>
                    <li><label><input type="radio" name="q10" value="D"> Adapt and find creative solutions.</label></li>
                </ul>
            </div>
            <div class="question">
                <p>11. What motivates you the most?</p>
                <ul class="options">
                    <li><label><input type="radio" name="q11" value="A"> Social recognition and excitement.</label></li>
                    <li><label><input type="radio" name="q11" value="B"> Inner peace and understanding.</label></li>
                    <li><label><input type="radio" name="q11" value="C"> Achievement and efficiency.</label></li>
                    <li><label><input type="radio" name="q11" value="D"> Creativity and innovation.</label></li>
                </ul>
            </div>
            <div class="question">
                <p>12. How do you handle emotional challenges?</p>
                <ul class="options">
                    <li><label><input type="radio" name="q12" value="A"> Share your feelings with others.</label></li>
                    <li><label><input type="radio" name="q12" value="B"> Process them internally.</label></li>
                    <li><label><input type="radio" name="q12" value="C"> Find practical solutions to address them.</label></li>
                    <li><label><input type="radio" name="q12" value="D"> Express them through creative outlets.</label></li>
                </ul>
            </div>
            <button type="submit">Submit</button>
        </form>
        <div id="result"></div>
    </div>
    <script>
        document.getElementById('quizForm').addEventListener('submit', function(event) {
            event.preventDefault();
            let answers = {
                q1: document.querySelector('input[name="q1"]:checked')?.value,
                q2: document.querySelector('input[name="q2"]:checked')?.value,
                q3: document.querySelector('input[name="q3"]:checked')?.value,
                q4: document.querySelector('input[name="q4"]:checked')?.value,
                q5: document.querySelector('input[name="q5"]:checked')?.value,
                q6: document.querySelector('input[name="q6"]:checked')?.value,
                q7: document.querySelector('input[name="q7"]:checked')?.value,
                q8: document.querySelector('input[name="q8"]:checked')?.value,
                q9: document.querySelector('input[name="q9"]:checked')?.value,
                q10: document.querySelector('input[name="q10"]:checked')?.value,
                q11: document.querySelector('input[name="q11"]:checked')?.value,
                q12: document.querySelector('input[name="q12"]:checked')?.value,
            };

            let result = determineCharacter(answers);
            document.getElementById('result').innerText = 'Your character is: ' + result;
        });

        function determineCharacter(answers) {
            let scoreA = 0, scoreB = 0, scoreC = 0, scoreD = 0;
            for (let key in answers) {
                if (answers[key] === 'A') scoreA++;
                if (answers[key] === 'B') scoreB++;
                if (answers[key] === 'C') scoreC++;
                if (answers[key] === 'D') scoreD++;
            }

            if (scoreA > scoreB && scoreA > scoreC && scoreA > scoreD) return 'The Sentiment Sage';
            if (scoreB > scoreA && scoreB > scoreC && scoreB > scoreD) return 'The Social Butterfly';
            if (scoreC > scoreA && scoreC > scoreB && scoreC > scoreD) return 'Hibernators';
            if (scoreD > scoreA && scoreD > scoreB && scoreD > scoreC) return 'The UAV (Unmanned Aerial Vehicle)';
            if (scoreA === scoreB && scoreA > scoreC && scoreA > scoreD) return 'Blueprint Boss';
            if (scoreA === scoreC && scoreA > scoreB && scoreA > scoreD) return 'Cloud Nine - Zone Out';
            if (scoreA === scoreD && scoreA > scoreB && scoreA > scoreC) return 'Your Personal 911';
            if (scoreB === scoreC && scoreB > scoreA && scoreB > scoreD) return 'Highway Reasoner';
            if (scoreB === scoreD && scoreB > scoreA && scoreB > scoreC) return 'The Karen';
            if (scoreC === scoreD && scoreC > scoreA && scoreC > scoreB) return 'Mister Guru';
            return 'a mix of characters';
        }
    </script>
</body>
</html>
