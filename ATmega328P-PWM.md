1-[Chose the timer](https://github.com/JonaBaron/ENGR-290/wiki/ATmega328P-Timer)

2-[Chose the PWM Mode](https://github.com/JonaBaron/ENGR-290/wiki/PWM-Modes)

3-[Setting the Prescaler](https://github.com/JonaBaron/ENGR-290/wiki/Prescaler)

4-[Setting the Duty Cycle](https://github.com/JonaBaron/ENGR-290/wiki/Duty-Cycle)

# Code example

PWM Control on ATmega328P
Timer Setup

c

void setup_timer0() {
    // Set Timer0 to Fast PWM mode
    TCCR0A |= (1 << WGM00) | (1 << WGM01);   // Fast PWM mode
    
    // Set prescaler to 64
    TCCR0B |= (1 << CS01) | (1 << CS00);     // Prescaler = 64
    
    // Set OC0A (PB3) as output
    DDRB |= (1 << PB3);                       // Set PB3 as output
}

Setting the Duty Cycle

c

void set_pwm_duty_cycle(uint8_t duty_cycle) {
    // Set the duty cycle (0-255)
    OCR0A = duty_cycle;  // Output compare register controls the duty cycle
}

Main Function

c

int main() {
    setup_timer0();  // Initialize Timer0 for PWM

    while (1) {
        // Gradually increase brightness
        for (uint8_t i = 0; i < 255; i++) {
            set_pwm_duty_cycle(i);  // Set duty cycle
            _delay_ms(10);           // Wait
        }
        
        // Gradually decrease brightness
        for (uint8_t i = 255; i > 0; i--) {
            set_pwm_duty_cycle(i);  // Set duty cycle
            _delay_ms(10);           // Wait
        }
    }
}