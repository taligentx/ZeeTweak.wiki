| Offset | Size | Type | Notes |
|--------|------|------|-------|
| 0x0-0x3F | 64 | fls | image0 header |
| <0x40> |  | fls | image0 body start |
| 0x40-0x731B | 29404 |  | ? |
| 0x731C-0x7323 | 8 | text | enter |
| 0x7324-0x735B | 56 |  | ? |
| 0x735C-0x7403 | 168 | text | G:  R:  Reg:    Fls:    OTP:    Mac:    FID:    ERR:    BW ch Param Wrong   OK  BW capture Param Wrong  F:%d   Rx Param Setting Wrong  Tx Setting Wrong    R:%d,%d |
| 0x7404-0x74EB | 268 |  | ? |
| 0x74EC-0x74FB | 12 | text | Secboot V0.6 |
| 0x74FC-0x7B9B | 1664 |  | ? |
| <0x7B9B> |  | fls | image0 body end |
| 0x7B9C-0x7BDB | 64 | fls | image1 header |
| <0x7BDC> |  | fls | image1 body start |
| 0x7BDC-0x24D1C | 119104 |  | ? |
| 0x24D1D-0x2537B | 1792 | image | boot logo (compressed RLE + color index) |
| 0x2537C-0x25543 | 360 | text | 0x802DC40 enter main encrypt Upload FPGA firmware... It takes about 20 seconds. Upgrade failed! Please restart and try again. upgrade successful! menu_Init.. screenshot_init.. end lcd_set_pwm.. end fpga_all_reset.. WAVE_DUTY_CTRL = %x end gray_Init.. end ui_all_Init.. end cursor_Init.. end fpga_waveout_ctrl.. waveout_Init.. |
| 0x25544-0x2556F | 44 |  | ? |
| 0x25570-0x255CF | 160 | text | Exit OK CALIB FAILED start chB: %d chB done: %d DONE T: F: Y1: Y2: dY: counter=%d timeCnt=%d period=%d freq=%d WAVE_FREQ_WORD= %d |
| 0x255D0-0x2574B | 636 |  | ? |
| 0x2574C-0x257B7 | 76 | text | read maxmin1 error!!!!!   read maxmin2 Error error error!!!!!   Limit |
| 0x257B8-0x4B017 | 153600 | image | 0x802E13C home screen |
| 0x4B018-0x4B021 | 10 | text | page: home |
| 0x4B022-0x4B7E3 | 2498 |  | ? |
| 0x4B7E4-0x4B8CD | 168 | image | measurement label background |
| 0x4B8CE-0x4B8CF | 2 |  | padding |
| 0x4B8D0-0x4B917 | 72 | text | Frq :   PKPK    Mea:    RMS AMP Duty    T+  T-   T  MAX MIN TOP Bas Dut- |
| 0x4B918-0x4B91B | 4 |  | padding |
| 0x4B91C-0x4B957 | 58 | image |  |
| 0x4B958-0x4B97B |  | image |  |
| 0x4B97C-0x4B9B7 |  | image |  |
| 0x4B9B8-0x4BA2B | 115 | text | view imgSel = %d  view imgIdx = %d  /   imgVal=%d Image view  Can't save XY   SAVE DONE   queue init done = %d |
| 0x4BA2C-0x4BBE7 | 412 |  | ? |
| 0x4BBE8-0x4BCF7 | 392 | text | sysParm.time_div = %d sysParm.fs = %d   fs*div*12 = %d    interp.longTemp_int = %d  sysParm.interpTimes = %d  sysParm.preDepth = %d sysParm.postDepth = %d    longTemp_int1 sysParm.col_len = %d  sysParm.start_col = %d    sysParm.end_col = %d  sysParm.trig_pos = %d sysParm.winAddrOffset = %d    Gain calib mode sysParm first init done! = %d CH1 CH2 start setting...W60X |
| 0x4BCF8-0x4BEFB | 516 |  | ? |
| 0x4BEFC-0x4DB2F |  | multiple images |  |
| 0x4DB30-0x4E0FB | 1291 | text | dmm uart init calib_keyCnt=%d key_cnt0=%d Factory claib mode Self-inspection Claib: 100mV Claib: temp Claib: 1.0A Claib: 100mA Please restart! DCV = 5.000V Res = 100.0K DCA = 1.000A DCmA = 100.0mA Done! Max 1000V Max 600mV Max 750V Max 10A Max 600mA USB/DMM Conflict! DC-1000V DC-600mV AC-750V AC-600mV DC-10A DC-600mA AC-10A AC-600mA DMM claib mode Save! NOT SAVE! Voice OFF Voice ON (V1.0) Run/Stop Single X Y Mode Back CH1=AC CH1=DC CH2=AC CH2=DC Triger=CH2 Triger=CH1 VIEW Generator 50% CH2 is ON CH2 is OFF Move down Move up DMM RES DMM Diode DMM Cap DMM Cont DMM DC-Vol DMM AC-Vol DMM DC-10A AUTO auto time out!!!!!!=================!!!!!!! cntTime=%d <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< edge_cnt=%d <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< timeBase_sel=%d <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< cntTime2=%d <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< edge_cnt2=%d <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< timeBase_sel2=%d <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< max min %d %d<<<<<<<<<< vertical done ! ch2_VolDiv_sel = %d maxdiff mindiff %d %d<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<\r sysParm.ch2_VolDiv = %d |
| 0x4E0FC-0x4E133 | 57 |  | ? |
| 0x4E134-0x4F2D4 |  | multiple images |  |
| 0x4F2D4-0x4F36B | 152 |  | ? |
| 0x4F36C-0x4FEE7 |  | multiple images |  |
| 0x4FEE8-0x5036F | 1256 | image | siggen full screen frequency |
| 0x50370-0x50633 | 708 | image | siggen full screen on/off |
| 0x50634-0x5158B | 3864 | image | siggen window |
| 0x5158C-0x515AD | 33 | text | -/1245789:;<<<<<<;:976431/-+)&%#! |
| 0x515AE-0x5165B | 191 |  | ? |
| 0x5165C-0x516D7 | 151 | text | !#%&)+-/134679:;<<<<<<;:9875421/%   ON  OFF C:  1999999999+ freq_hz timeout    sysParm.freq_calib_val=%d  batValue keyAdcVal= %d %d     Low power.. |
| 0x516D8-0x516D9 | 2 |  | line ending 0x0D 0x0A |
| 0x516DA-0x51F5B | 2079 |  | ? patterned data |
| 0x51F5C-0x5371F | 6140 |  | ? |
| 0x53720-0x5372D | 14 | text | measure_len=%d |
| 0x5372E-0x5373C | 15 |  | ? |
| 0x5373D-0x53AAC | 1088 | text | !"#$%&&'(())**++,,--...///00011122223333444455556666677777888888999999:::::::;;;;;;;<<<<<<<=========>>>>>>>>>?????????@@@@@@@@@@@AAAAAAAAAAABBBBBBBBBBBBCCCCCCCCCCCCCDDDDDDDDDDDDDDDEEEEEEEEEEEEEEEFFFFFFFFFFFFFFFFGGGGGGGGGGGGGGGGGGHHHHHHHHHHHHHHHHHHHHIIIIIIIIIIIIIIIIIIIIJJJJJJJJJJJJJJJJJJJJJJJKKKKKKKKKKKKKKKKKKKKKKKKLLLLLLLLLLLLLLLLLLLLLLLLLLMMMMMMMMMMMMMMMMMMMMMMMMMMMMMNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZShift   RTAuto  20  M |
| 0x53AAD-0x53AAF | 3 |  | padding |
| 0x53AB0-0x57F3F |  | multiple images |  |
| 0x57F40-0x57F4B | 12 | text | X1  X10 X100 |
| 0x57F4C-0x57FFF | 180 |  | ? |
| 0x58000-0x5BD13 |  | multiple images |  |
| 0x5BD14-0x5BF17 | 515 | text |  AC      DC      10X     100X    1X  Auto    normal  Rise    Fall    Manual  F_Meter:    Counter:     ON      OFF    CH1_20M:    CH2_20M:    Calib:AC gain   Calib:DC offset Calib:DC offset2    v3.0.6-III  Reset   Reset All   Upgrade successful! Please restart. Vol=2.5V    Vol 3.0V    Vol=3.0V    Vol 2.5V    Loading fpga firmware2...   Loading fpga firmware1...   Loading fpga firmware3...   start download...   uart_update_logic failed!   uart_init_flash failed! uart_download_init failed!  upgrade successful! |
| 0x5BF18-0x732F8 | 95234 |  | ? |
| 0x732F9-0x7354D | 725 | text | Init done. CLK: %.3fMHz, mem_addr=%x .Aextended standard data remote can tx %s %s, dlc: %d, id: 0x%x data%d: 0x%02x can tx done can rx %s %s, dlc: %d, id: 0x%x Can baud rate: %d with prescaler %d, SEG1/2: %dTQ/%dTQ test can SR: %x IR: %x TXERR: %x RXERR: %x passed failed Can test %s! RTC second interupt: 0x%x RTC alarm interupt: 0x%x RTC overflow interupt: 0x%x %d:%02d:%02d-%02d:%02d:%02d rtc cnt: 0x%x Enter stop in TestRTC Exit stop from alarm passed failed RTC test %s WDOG reset flag: %d not Wdog init load: %d, will %sbe stopped in debug Watchdog reset detected! WDOG counter: %d Implement main()! (null) %s |
| 0x7354E-0x737A7 | 650 |  | ? |
| 0x737A8-0x738BB | 315 | text | MII RMII Mac media: %s Mac macaddr: 0x%02x%04x Mac phyaddr: 0x%x Mac autoneg: 0x%x Mac interface: 0x%x Mac loopback: 0x%x Mac mdcscaler: 0x%x Mac duplex: 0x%x Mac speed: 0x%x yes no Mac phy autoneg done: %s, link status: %s Init done. CLK: %.3fMHz, RTC: %dHz |
| 0x738BC-0x73A0F | 356 |  | ? |
| 0x73A10-0x73AF7 | 240 | text | uart_init0 bytes(%d) ={ } %x ******************start fpga upload...**************************** ******************start mcu_cor2 upload...**************************** CPU Exception : %u r%d: %08x epsr: %8x epc : %8x |
| 0x73AF8-0x73CC7 | 480 |  | ? |
| 0x73CC8-0x73CDB | 19 | text | fni+    fni nan fni- |
| 0x73CDC-0x73D2F | 84 |  | ? |
| 0x73D30-0x73D7B | 76 | text | ../../../../../../../platform/component/FreeRTOS/tasks.c    Assert : %s %d |
| 0x73D7C-0x7402B | 656 |  | ? |
| <0x7402B> |  | fls | image1 body end |