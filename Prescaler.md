* The prescaler determines how fast the timer counts. It divides the clock frequency by a specific factor (like 1, 8, 64, etc.), slowing down the timer’s counting speed.
* This affects the PWM frequency. For example, if the ATmega328P runs at 8 MHz and you set a prescaler of 64, the timer counts at 125,000 counts per second (8 MHz / 64).
* The choice of prescaler allows you to fine-tune the frequency of the PWM signal to match the needs of your application.

# Code example
void setup_timer0() {

    // Set Timer0 to Fast PWM mode

    TCCR0A |= (1 << WGM00) | (1 << WGM01);   // Fast PWM mode

    // Set prescaler to 64

    TCCR0B |= (1 << CS01) | (1 << CS00);     // Prescaler = 64
}
