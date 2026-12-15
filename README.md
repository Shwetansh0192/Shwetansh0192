# Shwetansh

I build Python tools for defensive security and machine learning. Two questions shape my projects. What evidence should trigger an alert? When should an application decline to make a prediction?

## Windows event correlation

My SOC lab groups Windows logon failures by source IP and account. A Sigma rule selects event 4625, and a Python sliding window checks for five failures in five minutes. I use synthetic JSONL events so the detector can run locally without AWS credentials.

## Image classification

My FastAPI research demo separates upload validation from inference. With no checkpoints, it returns a null probability. With both EfficientNet models loaded, it averages their class probabilities. The scores are uncalibrated and unsuitable for clinical decisions.

## Tools

| Area | Tools I use |
| --- | --- |
| Detection engineering | Python, Sigma, Windows Security logs |
| Cloud infrastructure | Terraform, AWS VPC, security groups |
| Model serving | PyTorch, torchvision, FastAPI, Docker |
