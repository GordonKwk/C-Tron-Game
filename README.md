Tron game using embedded C with 2 versions. One for DE1-SOC and one for [CPUlator Simulator](https://cpulator.01xz.net/?sys=rv32-de1soc).

Game control:
Switches toggle for time acceleration. Each switch toggled halves the game clock period. 10 switches for up to 1024x clock speed.

Turn left: on the falling edge of button 1
Turn right: on the falling edge of button 0

Each player has 9 lives.
Double turn in the same clock to cancel the turning signal using hardware interrupts through an interrupt service routine (ISR) and an interrupt handler.
