# Unsupervised Anomaly Detection for the ATLAS Level-1 Trigger

The Standard Model has governed particle physics for over four decades but struggles to
explain certain phenomena. Therefore, the search for new processes that could elucidate
gaps in our current understanding is crucial. At CERN’s Large Hadron Collider, search
efforts mainly focus on targeting scientifically well-motivated experimental signatures.
Yet, in the absence of predefined targets, reliance on models may create blind spots in
the data. Searching these blind spots could potentially elucidate new physics and this
idea is especially powerful when considering the low-level data directly read out by the
ATLAS detector. The detector reads out far more data than can be processed, and as
a result, over 99% of all data is deleted in real-time by the Level-1 Trigger: a chain of
field programmable gate arrays optimized to accept for physics processes under study and
reject the unwanted data. Hundreds of millions of events rejected every second, possibly
containing something new.

Anomaly detection has become a popular approach when searching for new physics
without having to depend on theorized models to maximize search sensitivity. Deep
learning models based on autoencoder have been researched as a mechanism to detect
these specific anomalies. However, while these AE-based deep methods are effective in
representation learning and reconstruction, they may fall short in providing a tailored
solution for detecting anomalies. These methods rely on the availability of clean training
data to teach the model what “normal” samples are. This entails the development of
large, curated datasets which would inhibit the development and flexibility of an anomaly
detection-based Level-1 Trigger. Further, a preselected background may introduce bias
into the detection algorithm and thereby reintroduce model dependence.

A Latent Outlier Exposure based Level-1 Trigger is proposed to train an anomaly detector
in the presence of unlabeled physics anomalies. Latent Outlier Exposure involves
simultaneously inferring a binary label for each data point, indicating whether it is
anomalous, while updating the model parameters. Thereafter applying combination of
two losses that share parameters: one for the inferred normal and one for the inferred
anomalous data. This is tested on three different anomaly detection systems, one of which
includes a novel anomaly detection-based modification to the variational autoencoder’s
reparameterization trick. The models were tested on a dataset containing a mixture of
simulated Standard Model particle content and postulated, but still unobserved particle
content. Experimental results show potential benefits, specific to the extreme challenge
of developing an effective signal agnostic Level-1 Trigger
