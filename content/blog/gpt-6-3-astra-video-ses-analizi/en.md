---
title: "GPT-6.3 Astra: Video and Audio Understanding, Pricing and Codex"
description: "GPT-6.3 Astra launched on December 11, 2026. It hears audio directly as tokens and explores video with video_read. Capabilities, pricing, use cases and Codex."
date: 2026-12-14
topic: ai
tags: [openai, gpt-6-3-astra, multimodal, video-analizi, ses-analizi, codex]
draft: false
---

Whenever we wanted an AI to analyze a meeting recording, a product demo or a customer call, we used to take the same route. The audio was transcribed first, frames were pulled out of the video one by one, and the model commented on those pieces. Honestly, that approach worked most of the time, but something always got lost along the way. GPT-6.3 Astra, which OpenAI announced on December 11, changes this. **The model listens to audio directly and watches video by deciding for itself where to look.** That is exactly what everyone has been talking about for the past few days.

In this article we take a closer look at Astra 6.3. First we look at where it sits in the model family, then we move on to the part people are most curious about: video and audio understanding. At the end, we talk about how we can use the model inside Codex.

> **Scope of this article:** The model's overall profile, how audio and video understanding work, pricing, official use cases and usage in Codex. Coding benchmarks are only covered briefly.

## GPT-6.3 Astra at a glance

| Question | Answer |
|---|---|
| Release date | December 11, 2026 |
| API model name | `gpt-6.3-astra` |
| Context window | 1,050,000 tokens (up to 128K output) |
| Input / output | Text, image, audio and video (via `video_read`) / text only |
| Price (per 1M tokens) | $8 input, $40 output ($16 / $60 above 272K tokens) |
| Where is it available? | ChatGPT (Plus, Pro, Business, Edu, Enterprise), Codex and the API |

## Where does Astra 6.3 fit in the family?

OpenAI's models page separates the family quite clearly. Astra is the flagship for the hardest reasoning and coding work. Sol balances cost and intelligence, Luna is there for high-volume, cost-sensitive work, and Terra focuses on fast visual reasoning and computer use. We can think of it like a kitchen. Astra is the head chef who takes the hard dishes, while Luna is the team turning out the same dish quickly all day long.

We can choose the reasoning level between `low`, `medium`, `high`, `xhigh` and `max`. On top of that comes **persistent mode**. In this mode the model can work on a single request for hours, and in OpenAI's words sometimes for more than a day. In the API this feature is currently in beta and can run for up to 24 hours. There is good news on speed too. OpenAI says it has increased serving speed in standard and fast modes by 25%, making Astra 6.3 its fastest frontier model to date.

I want to add a small note here. Astra only outputs text. Realtime, speech generation and transcription endpoints are not available for this model. So Astra is a very good listener and watcher, but it is not a voice assistant that talks back. For realtime voice agents, OpenAI's separate realtime models come into play.

## Audio understanding: what transcripts miss

OpenAI explains this change quite openly. Earlier models relied on tools to analyze recordings. Speech was transcribed, or frames were extracted from the video. GPT-6.3 Astra instead **processes sound directly as tokens**, just like text and images.

Let's think about what that means in practice. Information that never shows up in a transcript now reaches the model too. A change in the speaker's tone, two people talking at the same time, music or noise in the background are all examples. In a customer call, the word "okay" always looks the same on paper, but said in an annoyed tone it means something completely different. Astra can catch that difference, and in my view this is the real gain in audio understanding.

Let's take a quick look at the technical side. Audio goes to the API as `input_audio`. Common formats such as wav, mp3, m4a, webm and ogg are all supported. There is a 20-minute limit per recording, so we need to split longer recordings into parts. There is no dedicated speaker diarization feature. Instead, the documentation suggests describing the roles in the prompt and having the model mark uncertain speakers as "unknown". For billing, audio counts as 20 tokens per second, which comes to 1,200 tokens per minute.

## Video understanding: a model that explores the video itself

The really interesting part is video. Astra does not swallow the video frame by frame from start to finish. Instead, it uses a built-in tool called `video_read` and **decides for itself which part of the video to look at and at what frame rate.** Because frames are encoded together, it uses fewer tokens than processing frames one by one. If the model thinks it missed something, it can go back to a few seconds of an hour-long video at a higher frame rate or listen to a short exchange again.

Audio and video work hand in hand here. The example in the documentation explains this nicely. Imagine we want to find the moment a price change appears on screen in a long presentation. The model first finds the moment the presenter says "the price changed" from the audio, then looks only at 12:29 to 12:31 at two frames per second. There is no need to scan the whole video at high resolution. That is roughly what we do ourselves when looking for something in a video. We first find roughly where it is, then slow that part down and watch it carefully.

The tennis demo in OpenAI's announcement is built on the same idea. In a rally filmed from a single camera angle, the model listens to the sound of each racket hit and watches the movement of the ball and the players. It then combines the two to reconstruct the ball's path in three dimensions, how high it cleared the net and where it bounced.

We can give the video to the model in two ways:

- **Hosted:** The video is uploaded with the Files API, OpenAI does the reading and the answer comes back in one response.
- **Client execution:** The video stays on our side. The model first asks for the video's details and then for specific time ranges, and our application sends back frames and audio clips. This path is recommended for projects with regional data restrictions.

The simplest hosted example looks like this:

```python
from openai import OpenAI

client = OpenAI()

# Upload the video to the Files API first
video = client.files.create(file=open("rally.mp4", "rb"), purpose="user_data")

response = client.responses.create(
    model="gpt-6.3-astra",
    tools=[{"type": "video_read", "execution": "server"}],
    input=[{"role": "user", "content": [
        {"type": "input_video_reference", "execution": "server", "file_id": video.id},
        {"type": "input_text", "text": "Where did each shot land? Include the timestamp of the first bounce after each hit."},
    ]}],
)
print(response.output_text)
```

As we can see, all we need to do is enable the `video_read` tool and attach the video with `input_video_reference`. Along with the answer we also get `video_read_call` items showing which ranges the model read, so we can see afterwards where the model looked in the video. There is no separate fee for reading a video. The frame and audio tokens processed are billed at the standard input rate, and if the same segment is read again, that is counted separately too.

## What do the results say?

On LVBench, which asks questions about hour-long videos, GPT-6.3 Astra reaches 90.6% accuracy. The previous version, GPT-6.2 Astra, scored 89.5%. At first glance that looks like a small gain, but the striking part is cost. The estimated cost per answer dropped from $5.11 to $0.26. Accuracy going up slightly while cost falls to roughly a twentieth shows that having the model read video selectively really pays off in practice.

The general benchmarks tell a similar story. In OpenAI's comparison, Astra scores 67.3% on Terminal-Bench 4.1, ahead of Gemini 4 Neon and Claude Fable 5.2, and it does so at around a tenth of Fable's cost per task.

## Where can we use it?

The official documentation and customer examples highlight a few areas:

| Area | Example |
|---|---|
| Voice agent quality control | Finding moments when an agent interrupts the caller, long silences and tone mismatches (LiveKit, Fin) |
| Product demos and training videos | Checking that the narration matches the steps on screen |
| Customer calls | Extracting refund requests with timestamps from long calls |
| Video production | Lip sync, speaker attribution and camera-motion analysis (Adobe) |
| Field inspection | Matching documents and specs against photos and video (Ramp Inspect) |
| Engineering | Improving designs by driving simulation tools (Mazda) |

The result Fin shared especially caught my attention. The model agreed with human judgment on 204 of 215 clips and got all 30 phone-compressed clips right. Considering how challenging phone-quality audio can be, that is a pretty good result.

Before getting started, two things are worth keeping in mind. First, the official documentation does not give a clear limit for maximum video length or upload size. If we are going to work with very long recordings, starting with a small test is a good idea. Second, OpenAI scans transcripts and selected frames of uploaded audio and video for safety. When working with sensitive recordings, it's worth checking the data policy.

## Astra 6.3 in Codex

Astra 6.3 is not only available in the API but also in Codex. To select the model, we can use the model picker in Codex or the `/model` command. Audio and video understanding are also available in Codex. We can drop a video or audio recording into the conversation and ask questions about it.

In my view, the most interesting change in Codex is that the model can now **watch and listen to what it builds.** OpenAI describes this as the model being able to watch and listen to what it produces and refine the result. Imagine we ask for a UI animation, a game scene or a voice app. The model doesn't only check whether the code runs, it can also check the result. In one example Ramp shared, Astra even made a walkthrough video of its work without being asked.

Persistent mode is also available in Codex. It is turned on with the infinity (∞) button next to the reasoning slider. This mode is meant for tasks that can take hours, such as an overnight code migration or a long optimization run. In the Mazda example, Astra drove simulation tools through Codex skills and improved a crash component over dozens of iterations.

For Plus, Pro and Business users, usage limits have also been tripled compared to GPT-6.2 Astra. So we don't have to save Astra only for hard tasks, we can comfortably try it for everyday work too. For daily use, I'd recommend trying the `medium` level. OpenAI also says this level delivers the highest scores at the lowest cost per task.

## Wrapping up

With GPT-6.3 Astra, video and audio analysis moves away from the "transcribe first, interpret later" approach to a setup where the model listens and watches directly. I think the most important change is that the model decides for itself where to look in a video. That raises accuracy and lowers cost significantly at the same time. In Codex, the model can now see and hear the result of the code it writes.

In the next article we look at the same topic from Google's side: we'll explore image, video and audio understanding in [Gemini 4 Carbon, Neon and Hydrogen](/en/blog/gemini-4-carbon-neon-hydrogen) and talk about where AI is heading. See you in the next article.

## Sources

The prices, limits and supported features described here may change as the model gets new versions. It is a good habit to verify them against the official documentation before use.

- [Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra/) – announcement, benchmarks, LVBench and the tennis demo
- [GPT-6.3 Astra model page](https://developers.openai.com/api/docs/models/gpt-6.3-astra) – context window, pricing, endpoints and limits
- [Video understanding guide](https://developers.openai.com/api/docs/guides/tools-video-understanding) – the `video_read` tool, hosted and client execution
- [Audio understanding guide](https://developers.openai.com/api/docs/guides/audio-understanding) – audio formats, limits and long-call analysis
- [What's new: GPT-6.3 Astra](https://learn.chatgpt.com/docs/whats-new/gpt-63-astra) – usage in ChatGPT and Codex, persistent mode
- [GPT-6.3 Astra System Card](https://deploymentsafety.openai.com/gpt-6-3-astra) – safety evaluations
