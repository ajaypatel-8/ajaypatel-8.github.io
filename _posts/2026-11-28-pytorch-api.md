---
title: "Deploying a PyTorch Sentiment Analysis API (MIDS DATASCI 255)"
layout: post
categories: [grad, ml, nlp]
published: true
---

For my MIDS DATASCI 255 final project, I built out an API to serve sentiment predictions using a pretrained DistilBERT model from Hugging Face, running on PyTorch. Users could submit a list of words, sentences, etc and receive positive and negative sentiment scores for each. However, the bulk of the work here was getting that model into a deployed service that could handle requests and scale with demand.

A lot of this was relatively new to me, which was exciting but also nerve-wracking at times. I used FastAPI and Pydantic to handle requests and validate the input + output. Redis caching was implemented so repeated requests wouldn't keep running the model over and over. Inference ran in a separate thread pool so it wouldn't interfere with the API's event loop. The model was also packaged in a Docker image so new containers wouldn't have to download it when starting up.

From there, I configured deployment on AWS EKS (Elastic Kubernetes Service), with images stored in ECR (Elastic Container Registry) and Kubernetes handling health checks, resource limits, and CPU-based autoscaling.

To make sure this all actually worked, I used k6 for load testing and Grafana to monitor the service and scaling behavior. The final saved run handled 34,233 requests over about ten and a half minutes, averaging roughly 54 requests per second with a 99th-percentile latency of 1.18 seconds and a 99.9% HTTP 200 rate. That test ramped up to 10 concurrent virtual users and was configured to send the same fixed input list about 95% of the time, so those results reflect a workload with lots of repeated requests benefiting from caching. I still don't think I'm an expert here by any means, but it was awesome to dip my toes into what makes a lot of data science work stand up and well, exist.
