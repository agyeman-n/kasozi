# Kasozi

A daily trivia and wordplay game. Each day has one hidden pattern: either a rule about how an answer is spelled, or a fact about the answer (for example where it comes in its list, its colour, or whether a character is female). The seven questions mix topics. You play against Kasozi, the mountain: answer seven questions by typing any correct answer, and you lose if your answer has the pattern. You are only told whether each answer was safe. At the end you can guess the pattern for a bonus.

The page is `index.html`, hosted with GitHub Pages at kasozi.com. The questions, answer lists and daily patterns live on the Kasozi server (a Cloudflare Worker in the private `kasozi-api` repository), which judges every answer and keeps the clock. The page receives one question at a time and learns the pattern only when the climb is over. The server also records each day's results, so the end screen can show how everyone climbed, how many fell at each question, and how rare each of your answers was.

To try the page against a server running on your machine, open it with `?api=http://localhost:8787`.
