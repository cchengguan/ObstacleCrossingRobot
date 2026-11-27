# ObstacleCrossingRobot

An Arduino robot that drives forward, crosses a ram, climbs over a block and stops at a wall before moving the servo to fire a ping pong ball over the wall. It then reverses back to its starting position.

**Main code:** `reverse/reverse.ino`

## Pin connections

| Pin | Component |
|-----|-----------|
| 3 | Servo |
| 8 | Ultrasonic ECHO |
| 9 | Ultrasonic TRIG |
| 10, 11 | Left motor |
| 12, 13 | Right motor |

## Code explanation

### `setup()`
Runs once at startup. It sets the pin modes, moves the servo to 130° and starts serial output at 115200 baud.

### `getDistance()`
- Sends a 10 µs pulse from the TRIG pin.
- Times the echo on the ECHO pin, waiting up to 20 ms.
- Calculates distance as `time × 0.0345 / 2`. It divides by 2 because the sound travels to the obstacle and back.
- Returns 0 if no echo is received.

### Motor functions
- `forward()` drives both motors forward.
- `backward()` swaps the HIGH and LOW signals to reverse both motors.
- `offall()` stops both motors and sets `stop` to 1 using a pointer.

### `servotest()`
Moves the servo to 50°, waits 1 second, then returns it to 130°.

### `loop()`
Runs repeatedly:
1. Reads the distance and prints it to the Serial Monitor.
2. If an obstacle is first detected within 13 cm, it stops the motors, moves the servo and records the time using `millis()`.
3. If `stop` is 0, it drives forward.
4. Once 1.4 seconds have passed since the recorded time, it reverses.

### Key variables
- `flag` ensures the obstacle sequence runs only once.
- `stop` tracks whether forward driving has ended.
- `count` stores the time recorded after the servo action.
- `reverseDelay` is the 1.4 second wait before reversing.
