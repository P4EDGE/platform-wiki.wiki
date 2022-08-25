# Apu sensor control example

P4 source code: [P4Edge examples](https://github.com/P4EDGE/examples/tree/main/sensor_control).

[Demo video](https://youtu.be/M1x9zTuZMq4) about the system in operation.

## Setup

![Pi1 pin setup](./img/pi_pins_led.png)
 - Pi1 led1_positive: left_top_4
 - Pi1 led1_negative: right_top_7
 - Pi1 led2_positive: left_bottom_2
 - Pi1 led2_negative: right_bottom_6

![Pi2 pin setup](./img/pi_pins.png)
 - Pi2 sensor_red: left_top_1
 - Pi2 sensor_grey: right_top_3
 - Pi2 sensor_blue: left_top_4

![Apu setup](./img/apu.png)
 - connect the network to APU port 1
 - connect pi1 to APU port 3
 - connect pi2 to APU port 4
## Start example
Open 4 terminals
- Term1
  - SSH to APU (p4/pcengines)
- Term2
  - SSH to APU (p4/pcengines)
- Term3
  - SSH to pi1 (pi/raspberry)
- Term4
  - SSH to pi2 (pi/raspberry)

### Term1
	sudo su
	cd ~/t4p4s
	ifconfig enp3s0 up
	ifconfig enp4s0 up
	./t4p4s.sh :sensor_l2 verbose p4rt

### Term2
	sudo su
	cd ~/t4p4s
	p4c-bm2-ss --p4runtime-files sensor.p4runtime.txt --toJSON sensor.json ./examples/sensor_l2.p4; python3.9 -m p4runtime_sh --grpc-addr localhost:50051 --device-id 1 --election-id 0,1 --config "sensor.p4runtime.txt,sensor.json"
When in p4rt shell

	te = table_entry["MyIngress.sensor_to_led"](action="MyIngress.change_values")
	te.match['hdr.sensor.id'] = "123"
	te.action["led_id"] = "100"
	te.insert

	te = table_entry["MyIngress.sensor_to_led"](action="MyIngress.change_values")
	te.match['hdr.sensor.id'] = "234"
	te.action["led_id"] = "200"
	te.insert
### Term3
	cd Sensors
	python led.py

### Term4
	cd Sensors
	python light.py
