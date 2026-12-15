# Shwetansh · Cybersecurity & AI

I build tools that turn Windows security logs into alerts and serve computer vision models through Python APIs. I’m especially interested in where these fields overlap, from validating untrusted uploads to deciding when a model should withhold a result.

## Cybersecurity · [SOC home lab](https://github.com/Shwetansh0192/soc-home-lab)

Five failed logons in five minutes can signal an attack or a service using an old password. My Python detector groups Windows event 4625 by source IP and account so an analyst can investigate the pattern. The lab includes a Sigma rule, synthetic logs and an AWS network defined in Terraform.

[Detection logic](https://github.com/Shwetansh0192/soc-home-lab/blob/main/scripts/analyze_events.py) · [Window boundary tests](https://github.com/Shwetansh0192/soc-home-lab/blob/main/test_events.py) · [Network configuration](https://github.com/Shwetansh0192/soc-home-lab/blob/main/terraform/main.tf)

## AI · [Oral image classification](https://github.com/Shwetansh0192/oral-screening)

I use PyTorch to train EfficientNet-B1 and B2 classifiers. The FastAPI service averages their scores when both are loaded. Without weights, it validates the upload and returns a null probability. This is a research demo with no clinical validation.

[Training loop](https://github.com/Shwetansh0192/oral-screening/blob/main/ml/train.py) · [Inference API](https://github.com/Shwetansh0192/oral-screening/blob/main/backend/app.py) · [Upload tests](https://github.com/Shwetansh0192/oral-screening/blob/main/tests/test_api.py)

## What I test

| Question | Expected behavior |
| --- | --- |
| Can failures across different accounts trigger one alert? | Each source and account pair has its own window. |
| Does a failure exactly five minutes later count? | Yes. One second later, the oldest event expires. |
| Can a renamed text file pass as a PNG? | The API decodes the image and rejects invalid content. |
| Can the demo generate a score without a model? | No. The response explicitly marks the score unavailable. |
