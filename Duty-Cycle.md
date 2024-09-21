Understanding Duty Cycle:

   * The duty cycle is the proportion of time the signal is HIGH (on) versus LOW (off) in one complete cycle of the PWM signal.
   * It's expressed as a percentage:
      *  0% Duty Cycle: The output is always LOW (the LED is off).
      *  100% Duty Cycle: The output is always HIGH (the LED is fully on).
       * Values in between control the brightness. For example:
           * 50% Duty Cycle: The LED is on half the time and off half the time, giving a dim light.
           * 25% Duty Cycle: The LED is on for one-quarter of the time, appearing dimmer than at 50%.

Setting the Duty Cycle in Code:

   * You set the duty cycle by writing a value (0 to 255 for an 8-bit timer) to the Output Compare Register (OCR0A).
   * For example, writing 127 to OCR0A sets the duty cycle to approximately 50% (since 127 is half of 255), dimming the LED to a medium brightness.

# Code example

void set_pwm_duty_cycle(uint8_t duty_cycle) {

    // Set the duty cycle (0-255)

    OCR0A = duty_cycle;  // Output compare register controls the duty cycle

}
