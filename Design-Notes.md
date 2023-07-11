## General Notes

One of the big things is that I wanted to adhere to the USB standard as closely as possible when implementing the downstream ports. Both to ensure reliable operation with most USB devices, but also to protect both the upstream and downstream devices from any harm. The first no-brainer step towards this was adding ESD protection. I am surprised how many hobbyist-level devices I see with no ESD protection at all, which is especially surprising when you consider how cheap and easy it is to add. Each USB port on the hub has a PROTEK SRV05-4-P-T7 on the data pins, wired in a flow-through configuration. The power output of the port is also connected to this to protect it from spikes. All of this ESD protection, and the shields of the USB ports, are tied together and kept isolated from USB ground. 

The second big thing with USB was implementing proper capacitance. Since this is a device that may be turning on and off devices quickly, I wanted to make sure I had ample capacitance to deal with any inrush. Each port has 141uF of ceramic capacitance on it, and all devices have more power rail capacitance than is called out in datasheets. 

The i2C USB Hub has 3 main parts; the hub, the power control, and the i2C interface. 

## USB Hub

The USB communications are handled by a standard USB hub ASIC. There are hundreds of options out there for USB hub controllers, of which I opted for the SL2.1A, a common USB hub in hobbyist projects. The SL2.1A was not my first choice, but the chip shortage forced my hand. Ideally, I was looking for a hub IC that was easy to solder, inexpensive, and supported MTT to allow for higher-speed communication. There is an MTT variant of the SL2.1A that is pin-compatible, but I have not been able to track down a source for these parts. 

## Power Control

The power control (both switching and current limiting) is handled per port by MT9700s, which are purpose-made USB power toggles intended for use in USB hubs and similar applications. One of these is also repurposed as a power input protection, connecting the Micro USB's power to the hub. The MT9700's power toggle is handled by driving an enable pin high or low, and it has a programmed current limit set with a resistor. To allow for variable current limits, a 2-resistor ladder is employed, with the ability to use either one or both resistors. By using 2 30k resistors, you get roughly a 120mA-per-port or 240mA-per-port limit. The first value was chosen to utilize a standard USB 500mA supply, and the second was chosen to allow full use of a 1A USB supply. Technically neither of these are standard or compliant USB Hub DFP current limits, but it is unlikely that many devices actively negotiate and check such things with the hub anyway. 

The MT9700 has quickly become one of my favorite ICs to use in such power-switching applications and has a lot of other nice features built in. For instance, it supports reverse current flow blocking, thermal shutdown, soft start ramping, and a very low 80mR ON resistance. 

## i2C Control 

i2C Control is implemented using a generic 8 bit GPIO expander, in this case the PCA9557. This is a very easy to use device, working with both 3.3v and 5v logic levels directly, and having only 4 control registers to manage (of which only 2 are actually useful). The first of these is a mode register, where you can set the pins to inputs or outputs. All pins are used as outputs in this case, but I still use this register as a way to put pins into a high-impedance mode. The second useful register is the output register, which will set pins that are set as outputs high or low based on its contents. One stumbling block to look out for is that all the IO are standard push-pull EXCEPT for IO0, which is only open-drain for reasons unknown. 

Also of annoying/confusing note on the PCA9557 is that one of the other registers is a polarity inversion register. If there is a 1 in the polarity inversion register, the port reads and writes the opposite value of what it was told to. I could see this being a useful feature in some odd edge-cases, but what is really annoying is that the default state of this register has half of the ports with their polarity inverted! So you need to make sure to clear that before normal use. 