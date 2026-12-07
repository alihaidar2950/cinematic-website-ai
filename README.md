# Build a cinematic website with AI, in 5 steps

<div dir="rtl">

الدليل الكامل للريل: كيف بنيت موقع سينمائي كامل لمطعم برغر، وحطّيته أونلاين، وما كتبت ولا سطر كود.
خمس خطوات: **الاستراتيجية، الفكرة، البناء، الفحص، وأونلاين.** وفيه كل البرومبتات اللي قلتها لـClaude.

🍔 الموقع اللي طلع: https://cinematic-burger-site.vercel.app

</div>

*The full guide to the reel: how I built a complete cinematic website for a burger restaurant and put it online without writing a line of code. Five steps: strategy, concept, build, check, live. Every prompt I gave Claude is below. English is under the Arabic in each step.*

> Emberline is a made-up restaurant. The burger photos and their motion are AI-generated.

---

## What you need / شو بدّك

<div dir="rtl">

| الأداة | ليش | السعر |
|---|---|---|
| **Claude** (التطبيق عالكمبيوتر، تبويب Code) | هوّي اللي بيبني الموقع | اشتراك فيه Claude Code (Pro أو أعلى) |
| **GitHub** | هون بيعيش الكود تبع موقعك | ببلاش |
| **Vercel** | بيحطّ موقعك أونلاين | في خطة ببلاش |
| **ChatGPT** | الصور (البرغر الحقيقي) | اشتراك |
| **Kling** | بيحرّك الصور ويعملها فيديو | اشتراك أو رصيد |

ما تخاف إذا ما عندك شي منزّل: Claude بيساعدك تنزّل كل شي خطوة خطوة (شوف الخطوة 1).

</div>

| Tool | Why | Cost |
|---|---|---|
| [Claude](https://claude.ai/download) (desktop app, Code tab) | Builds the site | A plan with Claude Code (Pro or higher) |
| [GitHub](https://github.com) | Stores your site's code | Free |
| [Vercel](https://vercel.com) | Puts the site online | Free Hobby plan |
| [ChatGPT](https://chatgpt.com) | Realistic images | Paid plan |
| [Kling](https://klingai.com) | Animates the images into video | Subscription or credits |

Nothing installed yet? Claude walks you through installing everything (step 1).

---

## Step 1: Strategy / الاستراتيجية

<div dir="rtl">

افتح Claude، واعمل session جديدة. هيدا كل الـsetup: ما في terminal وما في كود.
احكي معه بصوتك بدل ما تكتب، أسرع بكتير. فيك تحكيه عربي أو إنكليزي.
ما تقلّه "اعملي موقع" وبس: أعطيه الهدف، واطلب منه يخطّط معك.

</div>

Open Claude and start a new session. That is the whole setup. Talk to it (dictate) instead of typing. Don't just say "make me a website": give it the goal and ask it to plan with you.

What I said:

```text
This is the start of a new project, and my task is to build a full cinematic website
for a burger chain or restaurant. Before any code, show me all the tools I need,
and let's make a plan together.
```

```text
Assume I'm starting from scratch, walk me through what needs to be done with that in mind.
```

<div dir="rtl">

Claude رح يسألك أسئلة، متل أي مصمم شاطر: المطعم حقيقي ولا من خيالنا؟ أي ستايل؟ كيف منعمل الفيديوهات؟
أنا اخترت: brand من خيالنا، ستايل داكن (بيبيّن premium أكتر)، وKling للفيديو.

</div>

Claude asks questions like a good designer would: real or made-up brand, which style, how to make the videos. I picked a made-up brand, the dark style and Kling.

---

## Step 2: Concept / الفكرة والتصميم

<div dir="rtl">

Claude كتب ملفين:

- **SETUP.md**: كل الأدوات اللي لازم تنزّلها، بالترتيب.
- **DESIGN.md**: خطة الموقع. ملف نص بسيط مش كود، والـAI بيقراه قبل ما يبني أي شي. فيه الهدف، الـbrand، الألوان، وأهم شي **قصة الـscroll**: الزائر عم يعمل scroll وكأنو عم يتفرّج على فيلم، لحد ما يوصل لزر الطلب.

الملفين الحقيقيين اللي كتبهم Claude موجودين بـ [`example/`](example/)، فيك تاخد منهم.

وقبل البناء، قلتله ينزّل skill اسمها **find-skills**، هيدي بتخلّيه يلاقي لحاله المهارات اللي بيحتاجها (متل skill للتصميم، و**unslop** كرمال الموقع ما يطلع شكله متل كل مواقع الـAI).

</div>

Claude wrote two files: **SETUP.md** (every tool to install, in order) and **DESIGN.md** (the plan: goal, brand, colours and, most important, the scroll story). The real files are in [`example/`](example/). Before building, have it install the **find-skills** skill so it can find the design skills it needs on its own.

```text
I need you to install a skill called find-skills, which is the mother of all skills.
```

---

## Step 3: Build / البناء

<div dir="rtl">

قلتله يمشي بكل المراحل لحالو، وما يوقف يسألني بكل مرحلة. Claude بيقسّم الشغل لمراحل: الـbrand والألوان، المشاهد، الصفحات، والفحص. وإنت بتشرب قهوتك.

</div>

Tell it to run every phase without stopping. It splits the work into phases (brand, scenes, pages, checks) while you wait.

```text
I just want you to go through all the phases, don't stop at every phase.
Show me the final version.
```

---

## Step 4: Check / الفحص

<div dir="rtl">

هيدي الخطوة اللي بتفرّق بين موقع عادي وموقع محترف. Claude فتح الموقع لحالو بالمتصفح اللي جوّا التطبيق، وجرّبه عالكمبيوتر وعالموبايل، ولاقى غلطة (قسم المنيو كان عم يفرجي البرغر الغلط عالموبايل) وصلّحها.
الـAI بلا عيون ما بيعرف إذا الموقع بشع: لازم يفحص شغله.

</div>

Claude opened the site in the app's built-in browser, tested it on desktop and mobile, found a bug (the wrong burger on mobile) and fixed it. An AI that can't see its work can't tell if the site looks bad, so make it check.

If it doesn't do this on its own, ask:

```text
Open the site, test it on desktop and on mobile, and fix anything that looks wrong.
```

---

## Step 5: Live / أونلاين

<div dir="rtl">

Claude حطّ الموقع على Vercel، وصار إلو رابط حقيقي.
بعدين قلتله يخلّي البرغر حقيقي: ChatGPT عمل الصور، وKling حرّكهن. (إذا عندك ChatGPT، عندك Codex، وClaude بيقدر يحكي معه ويعمل الصور لحالو.)

</div>

Claude deployed the site to Vercel. Then I asked for a real burger: ChatGPT made the images and Kling animated them.

```text
I want you to make this burger super realistic.
From there use Kling to animate the image into a video, but make it super ultra realistic.
```

Result: https://cinematic-burger-site.vercel.app

---

## Want help with yours? / بدّك مساعدة بموقعك؟

<div dir="rtl">

إذا بدّك تبني موقعك، أو موقع لزبون، معي خطوة بخطوة: احجز جلسة 👇

</div>

Building your own site, or one for a client? Book a session with me: https://calendly.com/ali-iqan/30min

Made by [Ali Haidar](https://instagram.com/alihaidar.dev).
