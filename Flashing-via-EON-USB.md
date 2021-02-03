Below are instructions for flashing the bodyharness panda via a comma EON

1. SSH into the EON.
2. Attach to openpilot's tmux session: `tmux a`
3. Quit openpilot by pressing Ctrl-C. Once the screen shows `everything is dead`, press Ctrl-C one more time. The tmux session will terminate if you have not opened another tab within tmux.
4. Enter or make a directory where you can store personal data, for example `/data/mydata`. Create this with `mkdir /data/mydata`. Enter the directory: `cd /data/mydata`.
5. Clone the bodyharness panda repository with `git clone -b bodyharness https://github.com/csouers/panda`
6. Enter the board directory: `cd board`
7. Flash the firmware: `make recover` Note: You MUST run `make recover` otherwise OTA updates via CAN will NOT be possible!
8. After flashing or initial power-up, the panda will pulse red for 10 seconds before turning the LED off. With the vehicle off, press the brake pedal and observe the LED color on the panda. If it lights up blue with the vehicle off, that means you have a proper connection to the vehicle's body CAN bus.
9. Reboot the EON and finish the hardware installation if necessary.