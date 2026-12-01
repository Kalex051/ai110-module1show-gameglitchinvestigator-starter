# 💭 Reflection: Game Glitch Investigator

Answer each question in 3 to 5 sentences. Be specific and honest about what actually happened while you worked. This is about your process, not trying to sound perfect.

## 1. What was broken when you started?

- What did the game look like the first time you ran it?
    The first time I ran the game, it looked like a normal Streamlit number guesser with a difficulty menu, a text box, and a "Developer Debug Info" panel, but it was nearly impossible to win.  
- List at least two concrete bugs you noticed at the start  
  (for example: "the hints were backwards").
    The most obvious bug was that the hints were backwards guessing higher than the secret told me to "Go Higher!" instead of lower. I noticed the hints became un reliable on every other guess, because the code turned the secret number into text on even attempts, so numbers were compared like words. For example, "9" counts bigger than "10". On top of that, clicking 'New Game' didn't fully reset the game, and the attempts counter started at 1 so "Attempts left" was off by one. 
**Bug Reproduction Log**

Document at least 3 bugs you found. Add rows as needed.

| Input | Expected Behavior | Actual Behavior | Console Output / Error |
|-------|-------------------|-----------------|------------------------|
| Normal difficulty, secret is 50, guess 80 | "Go LOWER!" | "Go HIGHER!" (hint is backwards) | None, just wrong behavior |
| Run out of attempts, or win, then click New Game | A fresh game starts and you can guess again | The new secret is picked, but the status stays “lost” or “won,” so you still see “Game over” or “You already won” | None |
| Switch the sidebar from Normal to Easy (1-20) | The secret changes to a number from 1-20 | The secret stays the old one, which can be as high as 100 (check Debug Info) | None |
| Fresh page load on Normal, before guessing | "Attempts left" equals full limit | It's one lower than the limit, because attempts start at 1 | None |
| Make wrong guess as your first guess, the check Score in Debug Info | Score goes down by 5 | Score goes up by 5 on a "Too High" guess made on an even- numbered attempt |
---

## 2. How did you use AI as a teammate?

- Which AI tools did you use on this project (for example: ChatGPT, Gemini, Copilot)?
    I used Claude as my main AI helper to read through the code, explain the bugs, and draft the fixed logic_utils.py, app.py, and tests. 
- Give one example of an AI suggestion that was correct (including what the AI suggested and how you verified the result).
    Claude pointed out that app.py converted the secret number to text on even attempts, which main the game compare numbers like words. I verified it by opening Developer Debug Info to see a secret of 10 or higher, guessing a single digit on an even attempt, and watching the hint come out wrong. I also added a pytest test, test_numeric_comparison_not_string, that passes now.
- Give one example of an AI suggestion you did not accept as written (including what the AI suggested, why you rejected or changed it, and how you verified your version). It does not have to be a suggestion that was wrong: over-engineered, out of scope, harder to read, or a poor fit for this codebase all count.
    Claude suggested making Hard 1-200 with new attempt limits (Easy 8, Normal 6, Hard 5), but that was a design choice, not a required bug fix.  

---

## 3. Debugging and testing your fixes

- How did you decide whether a bug was really fixed?
    I decided a bug was fixed when I could repeat the exact steps that broke it and get the correct result, and when a pytest test for that bug passed. For the hints, for example, I guessed higher than the secret and checked that the game now said “Go LOWER!”
- Describe at least one test you ran (manual or using pytest)  
  and what it showed you about your code.
    I ran python -m pytest, and the test test_too_high_tells_player_to_go_lower passed, which showed that check_guess now returns “Go LOWER!” for a guess above the secret. I also ran test_numeric_comparison_not_string, which confirmed that 9 is treated as lower than 10 and not compared like text.
- Did AI help you design or understand any tests? How?
    Yes, Claude suggested a test for each bug I found and explained what each one checks. It helped me understand why comparing 9 and 10 as numbers behaves differently from comparing them as text.
---

## 4. What did you learn about Streamlit and state?

- How would you explain Streamlit "reruns" and session state to a friend who has never used Streamlit?
    Streamlit works by rerunning your entire Python script from top to bottom every time you click a button, type in a box, or change a setting. Because the script starts over each time, any normal variable gets wiped and set back to its starting value, which is like a game forgetting your progress after every move. Session state (st.session_state) is Streamlit’s way of fixing that. It’s a storage box that survives reruns, so things like the secret number, score, and attempts can be saved there and checked again on the next run. In this game, the code only picks a new secret if "secret" not in st.session_state, so the number is chosen once and then remembered instead of being re-rolled on every click.
---

## 5. Looking ahead: your developer habits

- What is one habit or strategy from this project that you want to reuse in future labs or projects?
    I want to keep writing tests that target each bug I find, such as a test that checks the hint direction and one that compares numbers instead of text. Running the game by hand told me something was wrong, but the tests gave me a quick way to check that the fix worked and stayed fixed. I also want to keep reproducing a bug myself before trying to fix it, so I understand what’s actually happening.
- What is one thing you would do differently next time you work with AI on a coding task?
    Next time I’ll run and test the AI’s code myself before trusting it, instead of relying on its explanation of what the code does. I’d also give the AI more context up front, like the README’s instructions and the full files, so its answers fit the assignment.
- In one or two sentences, describe how this project changed the way you think about AI generated code.
    AI generated code can look clean and confident while hiding real bugs, so I now treat it as a first draft that I have to read, run, and test. The game’s footer joking that the AI “claims this code is production-ready” stuck with me for that reason.
