# Module dependency

|Tech  |SW dependency| HW dependency|
|------|-------------|--------------|
|UART|||
|RS232|UART|Max233|
|Max233|UART||
|SRAM||BUS, SRAM chip, GAL|
|GAL|GAL programming|BUS|
|Wait|||
|OLED|OLED driver|BUS, GAL|
|ADC|Wait|BUS, ADC chip,GAL|
|Joystick|ADC|Joystick|