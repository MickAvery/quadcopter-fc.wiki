Here we'll look into guidelines to consider when choosing motors, ESCs, and batteries for multicopters. More importantly, we'll talk about how to match them with each other for optimal performance and to make sure we don't blow them up.

Most of the information here was taken from [this Hobby Warehouse post on exactly the same topic](https://www.hobbywarehouse.com.au/articles/the-matching-process-continued.html), with a few added information about the back-EMF constant.

## Start with the motor

### Kv (back-EMF constant)

Choose the Kv constant ([or back-EMF constant](https://en.wikipedia.org/wiki/Motor_constants)) that you need (this is **NOT** kilovolts - more about the Kv constant [here](http://learningrc.com/motor-kv/)). While it seems that the Kv constant has to do with the max RPM that the motor can handle, it actually relates more to the **torque** that it can apply. From my understanding, a lower Kv constant means less current is required to generate the same amount of torque as a higher Kv constant.

### Determine motor amperage.

There are two ways to get the motor amperage:

  1. From motor spec sheet

The motor manufacturer may provide a spec sheet to determine how much current the motor draws depending on certain conditions (Battery voltage, propeller type). For example, here's the spec sheet provided for the [EMAX MT2216 810Kv](https://www.emaxmodel.com/emax-cooling-series-multicopter-motor-mt2216-kv810.html) motor:

| Voltage (V) | Prop Size | Current(A) | Thrust (G) | Power (W) | Efficiency (G/W) | Speed (RPM) |
|-------------|-----------|------------|------------|-----------|------------------|-------------|
| 11.1        | EMAX8045  | 6.6        | 480        | 73.3      | 6.5              | 7440        |
|             | DJI9450   | 7.9        | 600        | 87.7      | 6.8              | 7200        |
|             | EMAX1045  | 9.8        | 670        | 108.8     | 6.2              | 6620        |
| 14.8        | EMAX8045  | 10.5       | 760        | 155.4     | 4.9              | 9320        |
|             | DJI9450   | 11.8       | 910        | 174.6     | 5.2              | 8020        |
|             | EMAX1045  | 14.6       | 950        | 216.1     | 4.4              | 7890        |

Since we have a 4S LiPo battery (Vbatt = 14.8V), and our propeller is EMAX1045 that comes with the motor, the motor's amperage rating is **14.6A** at ~90% efficiency. Keep that value in mind for later.

  2. Calculating amperage

If the manufacturer provides the motor's power rating, you can use this to calculate how much it draws with a given supply voltage. Take note that this power rating probably only applies on specific conditions like propeller type used, so don't expect the same power rating if these conditions are changed. **`A_motor = W_motor / V_batt`**.

## Choose ESC and battery based on motor amperage (A_motor)

The ESC and the battery both need to be able to provide the current that the motor needs to run efficiently. As a rule of thumb, choose ESCs and a battery that are able to provide twice the current that the motor needs.
```
A_esc >= (2 * A_motor)
A_batt >= (2 * A_motor)
```
The ESC amperage is easy to get since it's always on the package. If the EMAX MT2216 draws 14.6A, then we need at least a 30A ESC.

For the battery, some computation is needed. Take the battery capacity (in mAh) and multiply it by the discharge rate (in C). If your battery's capacity is 2800mAh and its discharge rate is 30C, then `A_batt = (2800mAh) * (30C) = 84A`, which is clearly more than twice the motor needs.

## Making sure you have enough thrust

Your motors need to provide enough thrust to lift your multicopter off the ground. A general rule is that the total thrust provided by the motors has to be more than twice the total weight of your multicopter. Referring to the MEAX MT2216 spec sheet from above, we get the thrust under certain conditions:

```
propeller: EMAX1045
v_batt: 14.8

thrust_per_motor = 950g

total_thrust = (4 motors) * (thrust_per_motor) = 3800g = 3.8kg
```

If we have a quadcopter using four EMAX MT2216 motors, then they're able to provide a total thrust of 3.8kg. That means our quadcopter's weight shouldn't go over 1.9kg.