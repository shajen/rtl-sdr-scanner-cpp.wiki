# Noise learner

To auto-detect transmissions, sdr scanner has to learn noise level every run. It takes first `n` seconds (defined in `config.json` as `noise_learning_time_seconds` default is `30` seconds). So if any transmission will appear in this period it's may not be detected by scanner later.

# Torn transmissions detector

Sdr scanner has feature to avoid recording torn transmission like below.

![](https://github.com/shajen/rtl-sdr-scanner-cpp/blob/master/images/torn_transmission.png?raw=1)

It takes first `n` seconds (defined in `config.json` as `torn_transmission_learning_time_seconds` default is `60` seconds) seconds.

# Auto-recording

So sdr scanner starts auto-recording transsmions after `noise_learning_time_seconds` + `torn_transmission_learning_time_seconds`.