# Switch to bash first
bash

# Then run the commands
mkdir -p ~/arduino-projects/blink
cd ~/arduino-projects/blink

# Create the blink sketch using printf (works in any shell)
printf '%s\n' \
  'void setup() {' \
  '  pinMode(LED_BUILTIN, OUTPUT);' \
  '}' \
  '' \
  'void loop() {' \
  '  digitalWrite(LED_BUILTIN, HIGH);' \
  '  delay(1000);' \
  '  digitalWrite(LED_BUILTIN, LOW);' \
  '  delay(1000);' \
  '}' > blink.ino

# Verify it looks right
cat blink.ino
# Switch to bash first
bash

# Then run the commands
mkdir -p ~/arduino-projects/blink
cd ~/arduino-projects/blink

# Create the blink sketch using printf (works in any shell)
printf '%s\n' \
  'void setup() {' \
  '  pinMode(LED_BUILTIN, OUTPUT);' \
  '}' \
  '' \
  'void loop() {' \
  '  digitalWrite(LED_BUILTIN, HIGH);' \
  '  delay(1000);' \
  '  digitalWrite(LED_BUILTIN, LOW);' \
  '  delay(1000);' \
  '}' > blink.ino

# Verify it looks right
cat blink.ino
