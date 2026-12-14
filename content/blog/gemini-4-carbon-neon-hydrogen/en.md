---
title: "Gemini 4 Carbon vs Neon vs Hydrogen: Image, Video and Audio"
description: "Gemini 4 Carbon, Neon and Hydrogen share a 1M-token multimodal window. How they differ, agentic video, audio analysis, Antigravity and where AI is heading."
date: 2026-12-15
topic: ai
tags: [gemini, gemini-4, multimodal, video-analizi, ses-analizi, antigravity]
draft: false
---

With Gemini 4, Google's model names changed too. There is no Pro or Flash anymore. Instead we have Carbon, Neon and Hydrogen. Carbon is the strongest model in the family, Hydrogen is the fastest, and Neon sits between the two. The part that interests me most in this article is **how these models analyze images, video and audio.** All three can take all of these in the same request, and in a long video they can pick out the parts that matter instead of looking at every frame.

In the previous article we talked about [video and audio understanding in GPT-6.3 Astra](/en/blog/gpt-6-3-astra-video-ses-analizi). In this one we get to know the Gemini 4 family. After going through image, video and audio understanding, we look at how we can use the models in Antigravity. Finally, we put the two big announcements side by side and talk about where AI is heading.

## Gemini 4 family at a glance

| | Carbon | Neon | Hydrogen |
|---|---|---|---|
| Role | Strongest model for long, hard work | Balance between depth and speed | Fast, economical everyday model |
| General availability | November 10, 2026 | November 18, 2026 | November 12, 2026 |
| Model name | `gemini-4-carbon` | `gemini-4-neon` | `gemini-4-hydrogen` |
| Price (per 1M tokens, input / output) | $4 / $20 | $3 / $15 | $1.50 / $7.50 |
| Thinking levels | low, medium, high | low, medium, high, xhigh | low, medium, high, xhigh |
| Free tier | No | No | Yes |

The shared features fit into a table too. Input and output share a single 1,048,576-token window. Output is text only. Google Search grounding, code execution, computer use and function calling are available on all three. The previous top model, Gemini 4 Argon, is being retired. After December 15, 2026, requests to that model are automatically routed to Carbon, so if we have a project using Argon, it's worth testing with Carbon now.

## Which one should we choose, and when?

Google's own recommendation is quite simple. Carbon is recommended for the hardest architecture, debugging, science and security problems, and Hydrogen for everyday coding and agent workflows. Neon sits between the two. I think Neon is also the most interesting model in the family. According to Google's early evaluations, Neon matches or in some places exceeds Carbon on overall quality, and it does so **at 3x the speed and 60% of the cost**.

In practice, the models are also used together. In the examples Google Cloud shared, teams give complex coordination to Neon and high-volume work to Hydrogen. We can compare this to a project team. Neon is the team lead who makes the plan, and Hydrogen is the developers running many tasks at once. The fact that more than 75% of Hydrogen and Neon requests run with tools enabled also shows that these models are mostly used as agents.

## Image understanding: boxes, masks and charts

On the visual side, Gemini 4 doesn't just describe a photo, it can also return what's in it as structured data. In object detection, `box_2d` coordinates for each object come back normalized to a 0–1000 range. We can also give our own description, such as "all green objects". For segmentation, a mask comes back along with the box. Up to 3,600 images can be sent in one request, which is plenty for processing a product catalog or hundreds of photos from a site in one go.

Reading dense charts is one of the highlights of this generation. On Chartography, which measures chart reading, Neon scores 73.5%, Carbon 72.5% and Hydrogen 66.6%. We can also set image resolution separately for each image between `low`, `medium`, `high` and `ultra_high`. The documentation says chart reading and dense document comprehension often need the `high` level.

There is a small distinction here. Gemini 4 models do not generate images. Image generation and editing is the job of a separate model, **Nano Banana 3**.

## Video understanding: static mode and agentic mode

There are two ways of working with video, and which one we choose depends largely on the length of the video.

**Static mode** is the default. The video is processed at 1 frame per second together with audio, and the model considers the audio and visual streams together. For short clips under 5 minutes and overall video summaries, this mode is quite sufficient. If we want, we can clip just a range with `start_offset` and `end_offset`, raise `fps` up to 24, or pick only frames, audio or transcript with `content_layers`. Only the selected part is billed.

**Agentic mode** is opt-in, and this is where the real novelty is. The model reads the transcript first, then loads only the visual segments it needs. Google says this mode is **up to 88% more token-efficient and gives about 7% higher quality on long-form videos**. It is recommended for videos longer than 5–10 minutes and for questions like "find the moment this topic comes up".

```python
from google import genai

client = genai.Client()
video_file = client.files.upload(file="presentation.mp4")

interaction = client.interactions.create(
    model="gemini-4-hydrogen",
    input=[
        # Enable agentic mode on the video part
        {"type": "video", "uri": video_file.uri, "mime_type": video_file.mime_type,
         "processing": "agentic"},
        {"type": "text", "text": "What are the three main arguments presented?"},
    ],
    background=True,
)
```

Because these requests can take a while, they run in the background with `background=True`, and the result is read when it's ready. We can tell whether the model actually navigated the video from the `processing_call` and `processing_result` steps in the response. It's also possible to send one video in agentic mode and another in static mode in the same request.

On limits, models with a 1M context can handle roughly 3 hours of video at low resolution and up to 1 hour at high resolution. The Files API accepts uploads of up to 20 GB on the paid tier. We can also pass public YouTube videos directly by URL. On LVBench, which measures long-video questions, Neon scores 89.0%. We shouldn't compare this score directly with the Astra result OpenAI shared, since each company runs its measurements on its own setup.

## Audio understanding: who, when and with what emotion?

On the audio side, Gemini 4 doesn't just transcribe a recording. The capabilities listed in the documentation are summarization, transcription and translation, **speaker diarization**, **emotion detection in speech and music**, analyzing specific segments in `MM:SS` format and understanding non-speech sounds like sirens or birdsong. Up to 9.5 hours of audio can be sent in a single prompt. Being able to pass a full day of training recordings in one go is quite a relief, in my opinion.

Speaker diarization and emotion detection are not separate APIs. They are requested through structured output. For example, we can define a schema with a speaker, timestamp and an emotion field such as `happy`, `sad`, `angry` or `neutral` for each speech segment. This approach is quite handy for finding the moment a customer got upset in a call center recording.

## The realtime side: Gemini 4 Live

Carbon, Neon and Hydrogen don't produce audio and don't support the Live API. There is a separate model for realtime voice and camera: **Gemini 4 Live**, released on December 2, 2026. It cuts the time to first audio to 0.39 seconds, offers more than 2,000 preset voices and, with **Proactive Video**, can watch a camera or screen feed and speak up on its own when the scene changes. Gemini 4 Live Translate, released alongside it, does speech-to-speech translation in more than 70 languages.

There is a long-running research project behind this. Google says it has been gradually bringing features first explored in Project Astra, such as screen sharing, video understanding and proactive responses, to Gemini Live, Search and glasses.

## Gemini 4 in Antigravity

I think Antigravity is where we feel the Gemini 4 family the most as developers. Carbon, Neon and Hydrogen are all available there.

Antigravity's **Orchestrator** can switch between Carbon and Hydrogen within the same session. Carbon steps in for a hard planning step, while Hydrogen quickly finishes repetitive, high-volume work. Carbon or Neon can coordinate Hydrogen subagents running in parallel. Google takes this setup a step further with **`/swarm`**, previewed alongside Carbon. A single prompt turns into a coordinated team of agents that we can follow in real time.

The numbers show this setup is not for nothing. On SWE-sweep, which measures hard software tasks, Neon scores 12.8% on its own but rises to 39.0% inside Antigravity. In other words, the same model performs very differently inside a good working environment.

There is also a nice addition on the voice side. Gemini 4 Live powers the **native voice mode** in both the Antigravity desktop app and CLI. Working with the agent by talking, without touching the keyboard, is now possible. I think showing the screen while coding and asking "what could be wrong here?" turning into a natural flow will be one of the most used features in the coming period.

## Where is AI heading?

When we put the two big announcements side by side, a shared picture emerges. I'd summarize it under a few headings:

| Direction | What we see |
|---|---|
| Natively multimodal | Flagship models take video and audio directly, without an extra tool |
| Perception works like an agent too | Astra's `video_read` tool and Gemini's agentic mode explore video on their own |
| Realtime voice agents | GPT-Live can speak while listening, Gemini 4 Live speaks up when the scene changes |
| Hours-long tasks | Persistent mode in Astra, coordinated agent teams with `/swarm` in Antigravity |
| Tiered families | Like Carbon / Neon / Hydrogen and Astra / Sol / Luna, the big model plans and the small one executes |
| Cost per task | Benchmark tables now show a "cost per task" column next to the score |
| World models | DeepMind sees simulating the world with Genie 4 as a crucial step toward AGI |

What catches my attention most among these is that perception has started to work like an agent too. A year ago, when we gave a model a video, we expected it to watch the whole thing. Now the model listens to the audio first, finds the relevant moment and looks closely only there. This approach both lowers cost and makes hours-long recordings genuinely usable.

A figure from Stanford's 2026 AI Index report summarizes this picture well. On OSWorld, which measures computer-use tasks, agent success rose from 12% to about 66%. Still, as the report reminds us, these agents fail roughly one in three attempts on structured benchmarks. That's why for important work we shouldn't remove human approval and test steps from the design.

## Wrapping up

The Gemini 4 family gives us a team rather than a single model. Carbon takes on the hard work, Neon handles balanced production, Hydrogen handles fast and economical work, and Gemini 4 Live takes over realtime voice and camera. On the video and audio side, agentic mode makes analyzing long recordings both cheaper and more accurate. Antigravity brings this team together in a single working environment.

Taken together with GPT-6.3 Astra, the direction is quite clear. AI is moving from a chat tool that reads text toward agents that see and hear the world and carry out long tasks on their own. In future posts, we can look at building a real video analysis flow with these models. See you in the next article.

## Sources

The prices, limits and model names described here can change quickly. Token calculations in particular differ slightly between official pages, so it is a good habit to check the current documentation before use.

- [Introducing Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/) – Neon announcement, benchmarks and Antigravity results
- [Gemini 4 Carbon now available](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available/) – Carbon general availability and `/swarm`
- [Introducing Gemini 4 Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/) – Hydrogen announcement and Orchestrator
- [Gemini API – Video understanding](https://ai.google.dev/gemini-api/docs/video-understanding) – static and agentic video processing
- [Gemini API – Audio understanding](https://ai.google.dev/gemini-api/docs/audio) – transcription, speaker diarization and emotion detection
- [Introducing Gemini 4 Live and Live Translate](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/) – realtime voice, Proactive Video and Antigravity voice mode
