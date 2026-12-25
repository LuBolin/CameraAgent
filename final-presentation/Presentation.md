145 WPM

# Timeline
- 0 - 30s problem statement
- 30s - 1:10 solution & application
- 1:10 - 2: demo voice and demo composition
- 2 - 2:40: technical detail
- 2:40 - 3:25: demo edit, caption & share
- 325 - 410: technical detail 
- 4:10 - 4:30: Work-buddy utilization (& praise)
- 4:30 - 4:45: Thanks and ending
- 4:45 - 5 buffer


## Intro & Problem 
How would you share the fun of photography with your parents? Maybe you'll teach them theories, maybe even practice with them. Or maybe, they can learn in some community classes. We all know practice makes perfect, and so what if a photo genie can live in their phone? Meet photo helper, who aids the whole flow, from providing guidance and assistance to taking a good photo, to getting ready to share the photos, as a story to tell.

## (Skip the more verbose slide on "The Problem")

## Our Solution
Photo Helper brings the whole photography journey into one app. Say what you want, like ‘make it brighter’ or ‘focus on the person in red,’ or use Smart Mode when you’re unsure. 

## Our Solution (Verbose)
The app adjusts the camera and guides your framing before taking the shot. Afterwards, describe your edits, review the results while keeping the original, and create a caption to tell the story. Finally, you are ready to share. From learning photography to capturing everyday life and meaningful moments, Photo Helper offers assistance at every step.

## Demo (Pre-capture)
Now let's see some demonstration of the photo taking process. We first see the manual.
(Demo video 1)
Then let's see the auto composition.
(Demo video 2)

## How its done
So then, how does it work? We send the model your spoken request, a reduced camera frame, telemetry, lens capability limits, and recent adjustments. It returns a strict JSON plan with up to eight ordered actions, or asks for clarification. For example, adjust brightness, focus on a subject, then capture after five seconds. The agent validates the schema, checks every action against an allow-list, and rejects plans from an outdated lens or session. Capture must come last and requires an explicit request. Validated actions execute locally through Library calls, translating requests into supported hardware values. The app verifies device state, rolls back failed setting changes, and keeps Reset available. The model proposes the plan, while your phone controls the hardware.

## Demo (Post-capture)
But the journey isn't complete, and half the fun of taking photos is sharing the story with friends and family. Lets see some demonstration of photo helper after a photo has been taken.
(Demo video 3)

## How its down
At each step, we give the model the context needed for that task. For editing, we provide the original photo, the current version, and the new request. Our prompt explicitly asks it to preserve identity, proportions, framing, and unrelated details, and avoid adding objects or beauty changes unless requested. The original helps reduce drift across edits, and each result is saved separately. For captions, we combine multiple photo into one image, alongside the current draft and feedback. The model returns the caption in a structured JSON response. The app checks its format, requires non-empty text, and trims excessive length. These checks validate the response structure, while users review the wording and accuracy. Finally, the devices passes the selected photos and caption to the chosen app, where the user completes sharing.

## Work Buddy
WorkBuddy’s Experts helped us investigate, challenge, and improve the app. We used Mobile Application Developer to trace issues, UI Designer to review clarity and recovery, and Software Workshop to implement and verify fixes on a physical phone. This specialist workflow delivered clearer chain of thinking, guidance and kept version tracking available for reversible changes.

## Thank you
Thank you to Tencent and the organisers for making this possible. We built Photo Helper to help people capture their perspective and share the stories behind their pictures. We’d love to hear your questions.