---
title: "Echosounder System Design - Firmware, TVG, and Acquisition Speed Improvements for a 200 kHz Transducer and Sea Test"
language: english

toc: true
categories:
  - Echosounder

full-width: true
tags:
  - Piezoelectric
  - Transducer
  - Ultrasound
  - Sea Test
  - Kayak
  - DIY 
  - Sonar

excerpt: A new echosounder version with faster acquisition, TVG (Time Variable Gain), and several processing improvements. Tests were carried out at sea with a 200 kHz transducer to evaluate the system under real operating conditions.

header:
    teaser: /assets/images/2026/Prueba_Mar_3/Teaser.png
---

[Español]({% post_url 2026-12-05-Prueba-en-mar-transductor-piezoelectrico-3 %})

## Goal of the actualization

The previous post presented the first sea-trial results obtained with the echosounder and a 200 kHz transducer. Reviewing those tests identified two clear areas for improvement:

- Faster echo acquisition;
- TVG to compensate for signal loss at greater depths.

These improvements make it possible to achieve refresh rates of up to 4-5 updates per second and cover depths from 0 to 25 meters without requiring any manual adjustments.

To test these improvements, several kayak runs were made along a sloping reef that descends to a sandy seabed. It is a useful test area because it combines rapid depth changes, different seabed types, and fish activity.

Runs were made in both directions, from the reef toward the sandy area and back again. This allowed rapid depth changes and different sound-reflection conditions to be checked. Fish also appeared in the water column, making it possible to test echo detection and processing. The following video shows a capture recorded during the trials.

{% include video id="1253293848" provider="vimeo" %}

## TVG: Time Variable Gain

Echo amplitude decreases as distance increases. As a result, echoes from greater depths are usually much weaker than echoes from closer targets and are difficult to display with the same gain.

To compensate for this effect, TVG (Time Variable Gain) was added directly to the application. Gain depends on the time elapsed since the acoustic pulse was transmitted:

$$ G(t) = G(1\,m)\cdot t^n $$

`G(1 m)` is the reference gain at one meter, and `n` is a configurable exponent between 0 and 2.

In theory, `n = 2` provides compensation for the loss caused by spherical propagation. In practice, it can be excessive because it amplifies both useful echoes and background noise. The exponent is therefore configurable, allowing the balance between visibility at depth and image cleanliness to be adjusted.

## Acquisition speed

In the previous version, all 7000 samples from each acquisition were sent over the serial port. The image used only 100 columns, refresh time was close to one second, and the result was noticeably pixelated.

It is not necessary to send every sample to draw the image. The full sample set is still required to calculate the bottom distance accurately, but each individual point does not need to be represented. Decimation was therefore added before the data is sent to the application. This reduced serial traffic and made it possible to increase horizontal resolution from 100 to 400 columns.

Bottom-distance calculations were also optimized. They previously used floating-point (`float`) variables, which require significant work from the microcontroller. Fixed-point arithmetic is now used with CMSIS-DSP and the Q16 format.

Together, these improvements reduced refresh time from almost one second to 0.1 seconds on the PC, a tenfold improvement. On Android, refresh is still limited to 0.2 seconds, probably by the event-management and interface-update system.


## Test captures

These images show different seabeds and depth profiles. They illustrate bottom detection and whether the system distinguishes fish or structure echoes.

### Sand-to-rock seabed, 11 to 3 meters

This capture passes from a sandy area at approximately 11 meters depth to rocky terrain at around 3 meters. The bottom line remains thin and well defined over the sand. Over the reef, it becomes thicker and more irregular because of multiple reflections from the rocks.

{:style="text-align:center;"}
![Prof11-3](/assets/images/2026/Prueba_Mar_3/Prof11-3.69.png)

### Rock-to-sand seabed, 5 to 11 meters

This image shows a descent from approximately 5 meters to 11 meters over sand. Several echoes are also visible in the water column and could correspond to fish.

{:style="text-align:center;"}
![Prof7-11](/assets/images/2026/Prueba_Mar_3/Pro7-11.png)

### Rock-to-sand seabed, 10 to 5 meters

The image shows an ascent from 10 meters to approximately 5 meters. A region with several suspended echoes is clearly visible in the water. These could be small fish or scattered schools.

{:style="text-align:center;"}
![Prof10-5](/assets/images/2026/Prueba_Mar_3/Prof10-5.png)

### Rocky seabed at 8 meters

This run was made over a relatively uniform seabed at approximately 8 meters. The small oscillations in the bottom line are caused by kayak movement due to the waves. Echoes isolated near the bottom may also be associated with fish.

{:style="text-align:center;"}
![Prof8](/assets/images/2026/Prueba_Mar_3/Prof_7.99.png)

### Sand-to-rock seabed, 8 to 1 meter

This capture approaches a rocky area that rises almost to the surface, from 8 meters to approximately 1 meter.

Echoes also appear below the main bottom line. They probably come from rocks outside the main acoustic-beam axis that are detected through secondary transducer lobes.

{:style="text-align:center;"}
![Prof8-3](/assets/images/2026/Prueba_Mar_3/Prof8-3.png)

### Fish detection

Several large fish are visible in this capture and are clearly differentiated from the bottom and signal noise.

{:style="text-align:center;"}
![Peces](/assets/images/2026/Prueba_Mar_3/Peces.png)

### Maximum depth

The maximum depth measured reliably during the tests was approximately 25 meters.

{:style="text-align:center;"}
![Prof_24m](/assets/images/2026/Prueba_Mar_3/Prof_24m.png)

Beyond this depth, echoes are too weak for the bottom-detection algorithm to calculate the depth reliably. Beyond approximately 24-25 meters, it becomes difficult to separate the useful signal from noise.

Increasing the gain of the analog signal-conditioning stage would improve the signal-to-noise ratio and allow the maximum measurement range to be extended.

{:style="text-align:center;"}
![Prof_--](/assets/images/2026/Prueba_Mar_3/Prof_--.png)

## Sonar configuration

The configuration is divided into two screens.

The first screen contains Bluetooth connection settings, minimum and maximum measurement distances, receive gain, and the TVG exponent.

{:style="text-align:center;"}
![Screen1](/assets/images/2026/Prueba_Mar_3/Screen1.png)

The second screen adjusts acquisition parameters such as the number of pulses, sampling frequency, and sonar operating frequency.

{:style="text-align:center;"}
![Screen3](/assets/images/2026/Prueba_Mar_3/Screen3.png)

The "Automatic" option calculates a suitable sampling frequency and pulse count based on the selected measurement distances. This avoids combinations that do not work well together.

{:style="text-align:center;"}
![Screen2](/assets/images/2026/Prueba_Mar_3/Screen2.png)

## Conclusions and next steps

The tests confirm that the echosounder operates over a broad depth range, from approximately 1 meter to around 25 meters. TVG helps keep both near and deep echoes visible without requiring continuous manual adjustment of the display.

The captures show sandy and rocky bottoms, rapid depth changes, and echoes consistent with fish. They also distinguish isolated echoes and more complex reflections near the bottom. Faster acquisition reduces pixelation and produces a smoother representation of the seabed profile.

The remaining improvements are mainly:

- Increasing analog gain to improve the signal-to-noise ratio and extend the maximum measurable depth;
- Testing logarithmic amplification to compress amplitude differences and better highlight echoes that are not from the seabed.

Logarithmic amplification could improve the visibility of fish or other suspended objects without allowing strong echoes from nearby targets to hide the rest of the information.
