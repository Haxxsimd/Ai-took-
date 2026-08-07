# Ai-took-
# 1. Install arduino-cli
sudo pacman -S arduino-cli

# 2. Add yourself to uucp group for serial access
sudo usermod -a -G uucp $USER
# LOG OUT AND BACK IN after this

# 3. Set up the CLI
arduino-cli core update-index
arduino-cli core install arduino:avr

# 4. Find your board
arduino-cli board list
# Should show something like /dev/ttyUSB0 or /dev/ttyACM0

# 5. Create a test sketch
mkdir -p ~/arduino-projects/blink
cd ~/arduino-projects/blink
cat > blink.ino << 'EOF'
void setup() {
  pinMode(LED_BUILTIN, OUTPUT);
}

void loop() {
  digitalWrite(LED_BUILTIN, HIGH);
  delay(1000);
  digitalWrite(LED_BUILTIN, LOW);
  delay(1000);
}
EOF

# 6. Compile and upload
arduino-cli compile --fqbn arduino:avr:uno .
arduino-cli upload -p /dev/ttyUSB0 --fqbn arduino:avr:uno .



