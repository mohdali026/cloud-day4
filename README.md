# Cloud Computing OJT: Day 4 tasks

## Task 1: Places on the AWS map
- Date I checked: 24 December 2026
- Regions = 40, Availability Zones = 127, CloudFront POPs (edge locations) = 750+

| Region in India | Code | Zones | Opt-in needed? |
|---|---|---|---|
| Mumbai | ap-south-1 | 3 | No |
| Hyderabad | ap-south-2 | 3 | Yes |

## Task 2: Distance from my laptop
- My city and internet (Wi-Fi or mobile): Ahmednagar  Wi-Fi.

| Region | My guess (1 = nearest) | Smallest time in ms |
|---|---|---|
| Mumbai | 1 | 0.200327 |
| Hyderabad | 2 | 0.194899 |
| Singapore | 3 | 0.207273 |
| Frankfurt | 4 | 0.396175 |
| Ohio | 5 | 0.454892 |

- Edge location that answered me: X-Amz-Cf-Pop: PNQ50-P1
- What surprised me: Network speed depends on both geographical distance and network routing.

## Task 3: Keep the shop open
- Plan I would choose for the shop (A, B, C or D), and why: plan A. Because it survives the common problems without paying for a second Region.
- My drawing: https://github.com/mohdali026/cloud-day4/blob/main/day04-drawing.png
## Task 4: Region for Sai Stationery
| Check | Mumbai | Hyderabad | Singapore | Ohio |
|---|---|---|---|---|
| Data stays in India? | yes | yes | no | no |
| Time from my laptop (ms) | 0.200327 | 0.194899 | 0.207273 | 0.454892 |
| t3.micro price per hour ($) | 0.0112 | 0.0112 | 0.0132 | 0.0104 |
| t3.micro price per month ($) | 8.18 | 8.18 | 9.64 | 7.59 |
| EC2, RDS and S3 available? | yes | yes | yes | yes |

- **Decision:** Mumbai (ap-south-1).
- **Reason 1 (data):** Mumbai is located in India, so the shop's data can remain within India.
- **Reason 2 (speed):**Mumbai is geographically closer to customers in Maharashtra and is expected to provide lower latency. My measured latency was 0.200327 ms compared with Hyderabad at 0.194899 ms.
- **Reason 3 (cost or services):** The small server costs $8.18 per month. Mumbai supports all three required services: EC2, RDS and S3.
- **What we give up:** We cannot select cheaper Regions because the data must stay within India.
- **I would change my mind if:** Hyderabad provides better speed or lower prices while satisfying all the requirements.
- **Place for the backup copy, and why:**Hyderabad (ap-south-2), because it keeps the backup within India and protects against a Mumbai Region failure.
