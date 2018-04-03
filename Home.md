Welcome to the LEDSign wiki!

Pseudo Code:
`

int h;
int m;
int s;

int generateGlobalTime(int h, int m, int s) {
	return h*60*60+m*60+s;
}

void extractH(int globalvar) {
	return global/(60*60);
}

void extractM(int h, int globalvar) {
        int temp = globalvar;
	// Wenn h wegfallen soll:
        // int h = extractH(globalvar); 
	temp = temp - h*60*60;
	return temp/60;
}

void extractS(int h, int m, int globalvar) {
        int temp = globalvar;
	// Wenn h wegfallen soll:
        // int h = extractH(globalvar); 
	// Wenn m wegfallen soll:
        // int m = extractM(globalvar); 
	temp = temp - h*60*60 - m*60;
	return temp;
}

int timer1_val=0;
int timer1_modus=0;

loop() {
	key1 = readIO(434);
	key2 = readIO(234);
	key3 = readIO(324);
	// Keydecoding
	if(key1 == 1 && old_key1 == 0) {	
		key = programming_key;
		//Start Timer
		timer1_val = 0;
		timer1_modus = 1;
	} else if(key1 == 0 && old_key1 == 1) {
		// Stop Timer
		timer1_modus = 0;
		if(timer1_val > 400) { // timer1_val in 10ms (loop Schritten)
			key = longpress_key1;
		}
		timer1_val = 0;
	} else if(key2 && old_key2 == 0) {
		key = mod_change;
	} else if(key3 && old_key3 == 0) {
		key = up;
	}
	old_key1 = key1;
	old_key2 = key2;
	old_key3 = key3;

	if(timer1_modus == 1) {
		timer1_val++;
	}

	if(status == counting) {

		if(tick == 1) {
			tick = 0;
			global = global  + 1;
		        if(global >= altert_thresh) {
				status = alert;
			}
			h = extractH(global);
			m = extractM(h, global);
		        s = extractS(h, m, global);
		}

		if(key == programming_key) {
			status = progr;
			modus = modus_sekunde;
		}

	} else if(status = progr) {
		// Arbeite auf h, m und s
		if(key == up) {
			if(modus == modus_sekunde) {
				i(s+1 > 60) {
					s = 0;
				} else {
					s = s +1;
				}
			}
			if(modus == modus_minute) {
				i(m+1 > 60) {
					m = 0;
				} else {
					m = m +1;
				}
			}
			if(modus == modus_stunde) {
				i(h+1 > 99) {
					h = 0;
				} else {
					h = h +1;
				}
			}
		}

		if(key == mod_change) {
			modus = (modus + 1)%3;
		}

		if(key == programming_key) {
			global = generateGlobalTime(h, m, s);
			status = counting;
		}
	} else if(status = alert) {
		// Alert!
		// Erlaube Wechsel in prog. modus
		if(key == programming_key) {
					status = progr;
		}
	}

	display(h, m, s);
}

`
