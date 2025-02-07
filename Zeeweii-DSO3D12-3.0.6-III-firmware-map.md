| Offset (Hex) | Size (Bytes) | Notes |
|-------------|-------------|-------|
| 0x000000-0x00003F | 64 | fls: image0 header |
| 0x000040 | | fls: image0 body start |
| 0x000040-0x00724B | 29404 | ? |
| 0x00724C-0x007253 | 8 | text: enter |
| 0x007254-0x00728B | 56 | ? |
| 0x00728C-0x007363 | 168 | text: G:  R:  Reg:    Fls:    OTP:    Mac:    FID:    ERR:    BW ch Param Wrong   OK  BW capture Param Wrong  F:%d   Rx Param Setting Wrong  Tx Setting Wrong    R:%d,%d |
| 0x007364-0x0074BF | 268 | ? |
| 0x0074C0-0x0074CB | 12 | text: Secboot V0.6 |
| 0x0074CC-0x007B7B | 1664 | ? |
| 0x007B7C | | fls: image0 body end |
| 0x007B7C-0x007BBF | 64 | fls: image1 header |
| 0x007BC0 | | fls: image1 body start |
| 0x007BC0-0x024DCB | 119104 | ? |
| 0x024DCC-0x02532B | 1792 | image: boot logo (compressed RLE + color index) |
| 0x02532C-0x0254BB | 360 | 0x802DC40 text: enter main encrypt Upload FPGA firmware... It takes about 20 seconds. Upgrade failed! Please restart and try again. upgrade successful! menu_Init.. screenshot_init.. end lcd_set_pwm.. end fpga_all_reset.. WAVE_DUTY_CTRL = %x end gray_Init.. end ui_all_Init.. end cursor_Init.. end fpga_waveout_ctrl.. waveout_Init.. |
| 0x0254BC-0x0254E7 | 44 | ? |
| 0x0254E8-0x02555F | 160 | text: Exit OK CALIB FAILED start chB: %d chB done: %d DONE T: F: Y1: Y2: dY: counter=%d timeCnt=%d period=%d freq=%d WAVE_FREQ_WORD= %d |
| 0x025560-0x02573B | 636 | ? |
| 0x02573C-0x02578B | 76 | text: read maxmin1 error!!!!!   read maxmin2 Error error error!!!!!   Limit |
| 0x02578C-0x04B90B | 153600 | 0x802E13C image: home screen |
| 0x04B90C-0x04B915 | 10 | text: page: home |
| 0x04B916-0x04C3B3 | 2498 | ? |
| 0x04C3B4-0x04C44D | 168 | image: measurement label background |
| 0x04C44E-0x04C44F | 2 | padding |
| 0x04C450-0x04C497 | 72 | text: Frq :   PKPK    Mea:    RMS AMP Duty    T+  T-   T  MAX MIN TOP Bas Dut- |
| 0x04C498-0x04C49B | 4 | padding |
| 0x04C49C-0x04C4D5 | 58 | image |
| 0x04C4D6-0x04C4FB | | image |
| 0x04C4FC-0x04C52F | | image |
| 0x04C530-0x04C58B | 115 | text: view imgSel = %d  view imgIdx = %d  /   imgVal=%d Image view  Can't save XY   SAVE DONE   queue init done = %d |
| 0x04C58C-0x04C6D7 | 412 | ? |
| 0x04C6D8-0x04C80F | 392 | text: sysParm.time_div = %d sysParm.fs = %d   fs*div*12 = %d    interp.longTemp_int = %d  sysParm.interpTimes = %d  sysParm.preDepth = %d sysParm.postDepth = %d    longTemp_int1 sysParm.col_len = %d  sysParm.start_col = %d    sysParm.end_col = %d  sysParm.trig_pos = %d sysParm.winAddrOffset = %d    Gain calib mode sysParm first init done! = %d CH1 CH2 start setting...W60X |
| 0x073A48-0x073BFB | 315 | text: MII RMII Mac media: %s Mac macaddr: 0x%02x%04x Mac phyaddr: 0x%x Mac autoneg: 0x%x Mac interface: 0x%x Mac loopback: 0x%x Mac mdcscaler: 0x%x Mac duplex: 0x%x Mac speed: 0x%x yes no Mac phy autoneg done: %s, link status: %s Init done. CLK: %.3fMHz, RTC: %dHz |
| 0x073BFC-0x073D93 | 356 | ? |
| 0x073D94-0x073E77 | 240 | text: uart_init0 bytes(%d) ={ } %x ******************start fpga upload...**************************** ******************start mcu_cor2 upload...**************************** CPU Exception : %u r%d: %08x epsr: %8x epc : %8x |
| 0x073E78-0x074057 | 480 | ? |
| 0x074058-0x07406B | 19 | text: fni+    fni nan fni- |
| 0x07406C-0x0740BB | 84 | ? |
| 0x0740BC-0x0740FF | 76 | text: ../../../../../../../platform/component/FreeRTOS/tasks.c    Assert : %s %d |
| 0x074100-0x07437B | 656 | ? |
| 0x07437C | | fls: image1 body end |
