```
Offset          Size    Notes
0-63            64      fls: image0 header
<64>                    fls: image0 body start
64-29467        29404   ?
29468-29475     8       text: enter
29476-29531     56      ?
29532-29699     168     text: G:  R:  Reg:    Fls:    OTP:    Mac:    FID:    ERR:    BW ch Param Wrong   OK  BW capture Param Wrong  F:%d   Rx Param Setting Wrong  Tx Setting Wrong    R:%d,%d
29700-29967     268     ?
29968-29979     12      text: Secboot V0.6
29980-31643     1664    ?
<31643>                 fls: image0 body end
31644-31707     64      fls: image1 header
<31708>                 fls: image1 body start
31708-150811    119104  ?
150812-152603   1792    image: boot logo (compressed RLE + color index)
152604-152963   360     0x802DC40 text: enter main encrypt Upload FPGA firmware... It takes about 20 seconds. Upgrade failed! Please restart and try again. upgrade successful! menu_Init.. screenshot_init.. end lcd_set_pwm.. end fpga_all_reset.. WAVE_DUTY_CTRL = %x end gray_Init.. end ui_all_Init.. end cursor_Init.. end fpga_waveout_ctrl.. waveout_Init..
152964-153007   44      ?
153008-153167   160     text: Exit OK CALIB FAILED start chB: %d chB done: %d DONE T: F: Y1: Y2: dY: counter=%d timeCnt=%d period=%d freq=%d WAVE_FREQ_WORD= %d
153168-153803   636     ?
153804-153879   76      text: read maxmin1 error!!!!!   read maxmin2 Error error error!!!!!   Limit
153880-307479   153600  0x802E13C image: home screen
307480-307489   10      text: page: home
307490-309987   2498    ?
309988-310157   168     image: measurement label background
310158-310159   2       padding
310160-310231   72      text: Frq :   PKPK    Mea:    RMS AMP Duty    T+  T-   T  MAX MIN TOP Bas Dut-
310232-310235   4       padding
310236-310295   58      image
310296-310331           image
310332-310391           image
310392-310507   115     text: view imgSel = %d  view imgIdx = %d  /   imgVal=%d Image view  Can't save XY   SAVE DONE   queue init done = %d
310508-310919   412     ?
310920-311311   392     text: sysParm.time_div = %d sysParm.fs = %d   fs*div*12 = %d    interp.longTemp_int = %d  sysParm.interpTimes = %d  sysParm.preDepth = %d sysParm.postDepth = %d    longTemp_int1 sysParm.col_len = %d  sysParm.start_col = %d    sysParm.end_col = %d  sysParm.trig_pos = %d sysParm.winAddrOffset = %d    Gain calib mode sysParm first init done! = %d CH1 CH2 start setting...W60X
311312-311827   516     ?
311828-317871           multiple images
317872-319162   1291    text: dmm uart init calib_keyCnt=%d key_cnt0=%d Factory claib mode Self-inspection Claib: 100mV Claib: temp Claib: 1.0A Claib: 100mA Please restart! DCV = 5.000V Res = 100.0K DCA = 1.000A DCmA = 100.0mA Done! Max 1000V Max 600mV Max 750V Max 10A Max 600mA USB/DMM Conflict! DC-1000V DC-600mV AC-750V AC-600mV DC-10A DC-600mA AC-10A AC-600mA DMM claib mode Save! NOT SAVE! Voice OFF Voice ON (V1.0) Run/Stop Single X Y Mode Back CH1=AC CH1=DC CH2=AC CH2=DC Triger=CH2 Triger=CH1 VIEW Generator 50% CH2 is ON CH2 is OFF Move down Move up DMM RES DMM Diode DMM Cap DMM Cont DMM DC-Vol DMM AC-Vol DMM DC-10A AUTO auto time out!!!!!!=================!!!!!!! cntTime=%d <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< edge_cnt=%d <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< timeBase_sel=%d <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< cntTime2=%d <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< edge_cnt2=%d <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< timeBase_sel2=%d <<<<<<<<<<<<<<<<<<<<<<<<<<<<<<< max min %d %d<<<<<<<<<< vertical done ! ch2_VolDiv_sel = %d maxdiff mindiff %d %d<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<<\r sysParm.ch2_VolDiv = %d
319163-319219   57      ?
319220-324564           multiple images
324564-324715   152     ?
324716-327367           multiple images
327368-328623   1256    compressed image: siggen full screen frequency
328624-329331   708     compressed image: siggen full screen on/off
329332-333195   3864    compressed image: siggen window
333196-333228   33      text: -/1245789:;<<<<<<;:976431/-+)&%#!
333229-333419   191     ?
333420-333570   151     text: !#%&)+-/134679:;<<<<<<;:9875421/%   ON  OFF C:  1999999999+ freq_hz timeout    sysParm.freq_calib_val=%d  batValue keyAdcVal= %d %d     Low power..
333571-333572   2       line ending 0x0D 0x0A
333573-335651   2079    ? patterned data
335652-341791   6140    ?
341792-341805   14      text: measure_len=%d
341806-341820   15      ?
341821-342828   1088    text: !"#$%&&'(())**++,,--...///00011122223333444455556666677777888888999999:::::::;;;;;;;<<<<<<<=========>>>>>>>>>?????????@@@@@@@@@@@AAAAAAAAAAABBBBBBBBBBBBCCCCCCCCCCCCCDDDDDDDDDDDDDDDEEEEEEEEEEEEEEEFFFFFFFFFFFFFFFFGGGGGGGGGGGGGGGGGGHHHHHHHHHHHHHHHHHHHHIIIIIIIIIIIIIIIIIIIIJJJJJJJJJJJJJJJJJJJJJJJKKKKKKKKKKKKKKKKKKKKKKKKLLLLLLLLLLLLLLLLLLLLLLLLLLMMMMMMMMMMMMMMMMMMMMMMMMMMMMMNNNNNNNNNNNNNNNNNNNNNNNNNNNNNNOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOOPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPPQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQQRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRRSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTTUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUUVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVVWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWWXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZZShift   RTAuto  20  M
342829-342831   3       padding
342832-360127           multiple images
360128-360129   12      text: X1  X10 X100
360130-360319   180     ?
360320-376083           multiple images
376084-376598   515     text:  AC      DC      10X     100X    1X  Auto    normal  Rise    Fall    Manual  F_Meter:    Counter:     ON      OFF    CH1_20M:    CH2_20M:    Calib:AC gain   Calib:DC offset Calib:DC offset2    v3.0.6-III  Reset   Reset All   Upgrade successful! Please restart. Vol=2.5V    Vol 3.0V    Vol=3.0V    Vol 2.5V    Loading fpga firmware2...   Loading fpga firmware1...   Loading fpga firmware3...   start download...   uart_update_logic failed!   uart_init_flash failed! uart_download_init failed!  upgrade successful!
376599-471832   95234   ?
471833-472557   725     text: Init done. CLK: %.3fMHz, mem_addr=%x .Aextended standard data remote can tx %s %s, dlc: %d, id: 0x%x data%d: 0x%02x can tx done can rx %s %s, dlc: %d, id: 0x%x Can baud rate: %d with prescaler %d, SEG1/2: %dTQ/%dTQ test can SR: %x IR: %x TXERR: %x RXERR: %x passed failed Can test %s! RTC second interupt: 0x%x RTC alarm interupt: 0x%x RTC overflow interupt: 0x%x %d:%02d:%02d-%02d:%02d:%02d rtc cnt: 0x%x Enter stop in TestRTC Exit stop from alarm passed failed RTC test %s WDOG reset flag: %d not Wdog init load: %d, will %sbe stopped in debug Watchdog reset detected! WDOG counter: %d Implement main()! (null) %s
472558-473207   650     ?
473208-473523   315     text: MII RMII Mac media: %s Mac macaddr: 0x%02x%04x Mac phyaddr: 0x%x Mac autoneg: 0x%x Mac interface: 0x%x Mac loopback: 0x%x Mac mdcscaler: 0x%x Mac duplex: 0x%x Mac speed: 0x%x yes no Mac phy autoneg done: %s, link status: %s Init done. CLK: %.3fMHz, RTC: %dHz
473524-473879   356     ?
473880-474119   240     text: uart_init0 bytes(%d) ={ } %x ******************start fpga upload...**************************** ******************start mcu_cor2 upload...**************************** CPU Exception : %u r%d: %08x epsr: %8x epc : %8x
474120-474599   480     ?
474600-474619   19      text: fni+    fni nan fni-
474620-474703   84      ?
474704-474779   76      text: ../../../../../../../platform/component/FreeRTOS/tasks.c    Assert : %s %d
474780-475435   656     ?
<475435>                fls: image1 body end
```