<p align="center">
  <a href="README.md">Português</a> · English · <a href="README.ru.md">Русский</a>
</p>

> Important note: this application is under continuous development. This is a public pre-release.

# Geely Battery

Geely Battery is a telemetry application for Geely vehicles with Android Automotive.

## Trips

The application saves the data for each trip. You can see the details after the trip.

![Trip details](imgs/trip-detail.png)

## Live trip

The live screen shows the trip data in real time.

![Live trip](imgs/live-trip.png)

## Charge sessions

The application saves the data for each charge session. You can see the details after the charge session.

![Charge session details](imgs/charge-detail.png)

## Live charge

The live screen shows the charge data in real time.

![Live charge](imgs/live-charge.png)

## Charge cost

The application calculates the charge cost. Set the energy price to get the cost.

<!-- Add an image of the charge cost here. -->

## History

The History screen combines your trips and charge sessions. The chart shows the sessions in an easy-to-understand timeline.

![Trip and charge history](imgs/history.png)

## Trip sessions

The screen shows the trip sessions.

![Trip sessions](imgs/trip-list.png)

## Charge sessions

The screen shows the charge sessions.

![Charge sessions](imgs/charge-list.png)

## Helpers

![Helpers screen](imgs/helpers.png)

### Temperature mode

Turn the high-beam adjustment knob repeatedly to activate this mode. The mode temporarily changes the media controls into climate controls.

Use the up and down controls to increase or decrease the temperature. Use the left and right controls to adjust the fan speed.

The application makes sounds when the mode is activated or deactivated.

### Charge limiter

Set the charge limit to X%. The helper stops the car from charging when the battery reaches the limit.

## ECOCOACH (beta)

ECOCOACH analyzes driving in real time. It calculates a provisional score from 0 to 100.

The calculation uses traction demand, acceleration, and changes in acceleration. It also identifies coasting, regeneration, and acceleration followed by braking.

The screen shows the causes that affect the score. The score evaluates driving smoothness and demand. It does not directly measure energy efficiency.

This function is in beta.

## Download

[Download the latest release.](https://github.com/Timoteohss/geelybattery_releases/releases/latest)

Install the application like any other app in the center.

The IHU must be unlocked.

Use only an APK from this repository.

The application can also update itself from the **Settings** screen.
