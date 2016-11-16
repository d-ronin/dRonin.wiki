# Basic Configuration

| Protocol          | Min (us) | Neutral (us) | Max (us) | Refresh Rate (per bank) |
|-------------------|----------|--------------|----------|-------------------------|
| PWM ESC           | 1000     | ~1030        | 2000     | 400 Hz                  |
| Analog Servo      | 1000     | 1500         | 2000     | 50 Hz                   |
| Digital Servo     | 1000     | 1500         | 2000     | Check servo specs       |
| Fast Servo (tail) |          | 760          |          | 560 Hz                  |
| Oneshot125        | 125      | ~132         | 250      | SyncPWM                 |
| Oneshot42         | 42       | ~46          | 83       | SyncPWM                 |
| Multishot         | 5        | ~7           | 25       | SyncPWM                 |