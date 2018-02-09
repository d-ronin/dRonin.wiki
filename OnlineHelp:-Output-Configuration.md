
![Screen Shot](https://i62.servimg.com/u/f62/12/35/05/80/online11.png)

| Protocol          | Min (us) | Neutral (us) | Max (us) | Refresh Rate (per bank) |
|-------------------|----------|--------------|----------|-------------------------|
| PWM ESC           | 1000     | ~1030        | 2000     | 400 Hz                  |
| Analog Servo      | 1000     | 1500         | 2000     | 50 Hz                   |
| Digital Servo     | 1000     | 1500         | 2000     | Check servo specs       |
| Fast Servo (tail) |          | 760          |          | 560 Hz                  |
| Oneshot125        | 125      | ~132         | 250      | SyncPWM                 |
| Oneshot42         | 42       | ~46          | 83       | SyncPWM                 |
| Multishot         | 5        | ~7           | 25       | SyncPWM                 |
| Dshot600          | n/a      | ~48          | n/A      | Dshot600                |

Performance wise OneShot and Dshot do provide much faster ESC response time. The presumable "slower" OneShot125 is good enough and there is no significant gain with any of the faster protocols. These protocols are even more sensitive to signal noise. This being said, Dshot protocol does not need any calibration which makes setup somewhat easier.

Also see [[OneShot125|User-Guide:-OneShot125]].