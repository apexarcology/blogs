---
title: "Welcome to the Apex Arcology blog"
date: 2026-12-05
description: "How we put our homelab to work at Apex Arcology, what we check ourselves and how we put these posts together."
categories: ["workflows"]
tags: ["getting started"]
draft: false
---

The application we use to review photos before we publish them runs in our homelab. If the Kubernetes pod running it keeps restarting, I get an alert in Discord. Usually that sends me to Grafana, then to the pod logs and finally into the repository to see what needs changing.

One of the jobs we'd like to hand off to Bram, our SRE agent, is figuring out why the pod restarted. If he can put what he found in a GitHub issue, Brooks, our coding agent, can pick it up from there.

After the change goes out, I'm still going back to Grafana. I want to see if the pod restarted again.

## What we try in the homelab

When we're picking a model for Brooks, one of the numbers we get back is how many tokens a second it generates on our GPU. What I'm usually waiting on is the pull request. So we also time how long the coding jobs take and run our own tests against the code we get back.

This is where we keep notes on what we're building at Apex Arcology, from the hardware we run those models on to the software we use in the photography studio. We're also putting together workflows for legal and financial work. As we write about those, we'll cover what we give the agent and where it has to wait for a person to review the work.

## How we put a post together

We use AI to help draft posts, summarize our notes and catch things we missed. A person writes, reviews and approves each post before it goes up. When we have a working example we'll include it. If we find out later that we got something wrong, we'll correct it here.

## The blog itself

We use Hugo to build the blog and GitHub Pages to publish it. This was the first public site where we used the [Apex Arcology brand guidelines](https://github.com/apexarcology/blogs/tree/main/asset). If you're curious about the colors or the type we use here, that's where you'll find them.
