# Noise-Box
A portable ESP32-based soundboard that plays WAV files from an SD card. Cycle through 10 sound banks with 5 sounds in each bank. Audio through a small speaker (MAX98357A) or through either a 3.5mm line out or 1/4 inch line out (PCM5102A)

*build video coming soon..*

# Features

![20251004_152042](https://github.com/user-attachments/assets/a23d9baf-ed34-4f63-8ff7-c2598110f704)
![20251004_152103](https://github.com/user-attachments/assets/5d33b168-f136-4942-bb1b-ba3b07119356)
![20251004_152112](https://github.com/user-attachments/assets/e64d349e-1623-4fe7-8294-bc59ad063fd8)

+ Plays 16-bit PCM WAV files (mono or stereo, but mono preferred)

+ 5 trigger buttons for sounds, 1 button for switching banks

+ 10 banks for 50 sounds total

+ Easy sound swapping via micro sd card

+ Preemptive playback (new button interrupts the old sound)

+ Button retrigger restarts the sound immediately

+ Volume Control: Hold down the 'next' button and press button 1 for volume down or button 5 for volum up

+ Stop sound mid-playback by holding 'next' and pressing button 3

+ Outputs to onboard speaker and line-level jacks (3.5 mm and 6.35 mm)

+ Rechargeable battery and such

# Wiring

## Components

[<ins>**ESP32 Dev Board**<ins>](https://www.aliexpress.us/item/3256806184073250.html?spm=a2g0o.productlist.main.41.4919mCSlmCSlT8&algo_pvid=9df700a8-368b-402c-9b46-1e933b599846&algo_exp_id=9df700a8-368b-402c-9b46-1e933b599846-40&pdp_ext_f=%7B%22order%22%3A%22239%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%2113.60%210.99%21%21%2196.66%217.02%21%402103201917590262275278171ec948%2112000036928933512%21sea%21US%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3A5ed76ad4%3Bm03_new_user%3A-29895%3BpisId%3A5000000174221210&curPageLogUid=lMOoI0wRVrVL&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005006370388002%7C_p_origin_prod%3A)

[<ins>**Micro SD card module**<ins>](https://www.aliexpress.us/item/3256806365059572.html?spm=a2g0o.productlist.main.56.144255f5PygTmm&algo_pvid=a9815263-4ac3-416c-863b-d1ad081f9b84&algo_exp_id=a9815263-4ac3-416c-863b-d1ad081f9b84-55&pdp_ext_f=%7B%22order%22%3A%2245%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%214.32%210.99%21%21%2130.72%217.08%21%402101ef5e17590264256754383e4982%2112000037643564713%21sea%21US%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3A5ed76ad4%3Bm03_new_user%3A-29895%3BpisId%3A5000000174221210&curPageLogUid=gilE8tDByqhm&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005006551374324%7C_p_origin_prod%3A)

[<ins>**MAX98357A**<ins>](https://www.aliexpress.us/item/3256809296392763.html?spm=a2g0o.productlist.main.10.29fa24dbuD53X7&algo_pvid=e010e96d-5236-41d2-9755-21a3762eec53&algo_exp_id=e010e96d-5236-41d2-9755-21a3762eec53-9&pdp_ext_f=%7B%22order%22%3A%22100%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%2125.54%219.82%21%21%21181.53%2169.83%21%40210318ec17590264900603932e2df0%2112000049240097024%21sea%21US%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3A5ed76ad4%3Bm03_new_user%3A-29895%3BpisId%3A5000000174221210&curPageLogUid=Jfwp1RD1klGD&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005009482707515%7C_p_origin_prod%3A)

[<ins>**PCM5102A**<ins>](https://www.aliexpress.us/item/3256808713100096.html?spm=a2g0o.productlist.main.9.4546144bzYNp0a&algo_pvid=ebe6a101-a7d6-4723-b413-4ebfd3dfef70&algo_exp_id=ebe6a101-a7d6-4723-b413-4ebfd3dfef70-8&pdp_ext_f=%7B%22order%22%3A%22191%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%212.26%210.99%21%21%212.26%210.99%21%402103244417590265375778627e49db%2112000047135306472%21sea%21US%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3A5ed76ad4%3Bm03_new_user%3A-29895%3BpisId%3A5000000174221208&curPageLogUid=TChQOXJ1wMJT&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005008899414848%7C_p_origin_prod%3A)

[<ins>**5 trigger buttons + 1 bank button**<ins>](https://www.aliexpress.us/item/3256801441471919.html?spm=a2g0o.order_list.order_list_main.52.74241802jDbs4C&gatewayAdapt=glo2usa)

<ins>**[LiPo battery](https://www.aliexpress.us/item/3256809280781003.html?spm=a2g0o.productlist.main.9.55efipm0ipm0bL&algo_pvid=fb3ac5ff-53c1-4840-a399-80e986b5e393&algo_exp_id=fb3ac5ff-53c1-4840-a399-80e986b5e393-8&pdp_ext_f=%7B%22order%22%3A%22186%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%2110.76%217.75%21%21%2176.45%2155.04%21%402101c80217590266700034994eb1cf%2112000049194371850%21sea%21US%216108065888%21X%211%210%21n_tag%3A-29919%3Bd%3A5ed76ad4%3Bm03_new_user%3A-29895&curPageLogUid=9pENlsZNvNag&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005009467095755%7C_p_origin_prod%3A), [TP4056 charger](https://www.aliexpress.us/item/3256804241424963.html?spm=a2g0o.productlist.main.1.3e052a22aRq7pU&algo_pvid=2d7cc3ae-311e-47f0-8ffd-5b23cd9c2e60&algo_exp_id=2d7cc3ae-311e-47f0-8ffd-5b23cd9c2e60-0&pdp_ext_f=%7B%22order%22%3A%224823%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%211.62%211.62%21%21%211.62%211.62%21%402103241117590267268675115e8fd6%2112000031198236975%21sea%21US%216108065888%21X%211%210%21n_tag%3A-29919%3Bd%3A5ed76ad4%3Bm03_new_user%3A-29895&curPageLogUid=QVDozmqXDAPR&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005004427739715%7C_p_origin_prod%3A), [power switch](https://www.aliexpress.us/item/3256807619399290.html?spm=a2g0o.order_list.order_list_main.310.30e31802xxOJnA&gatewayAdapt=glo2usa)**<ins>

[**MT3608 Boost Converter**](https://www.aliexpress.us/item/3256806885831115.html?spm=a2g0o.productlist.main.15.69c859faOCD4mM&algo_pvid=df823e5b-21a3-4fea-b072-507e3b959467&algo_exp_id=df823e5b-21a3-4fea-b072-507e3b959467-14&pdp_ext_f=%7B%22order%22%3A%2229%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%214.46%210.99%21%21%2131.71%217.05%21%402101ea7117590275403892289e2e15%2112000039311821661%21sea%21US%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3A5ed76ad4%3Bm03_new_user%3A-29895%3BpisId%3A5000000174221208&curPageLogUid=29WEsG8PRY0E&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005007072145867%7C_p_origin_prod%3A)

[<ins>**Little Speaker**<ins>](https://www.aliexpress.us/item/3256801440345695.html?spm=a2g0o.order_list.order_list_main.193.30e31802xxOJnA&gatewayAdapt=glo2usa)

[**Output Jack**](https://www.aliexpress.us/item/3256805402949123.html?spm=a2g0o.productlist.main.14.16b219539zrCzn&algo_pvid=deb65f5a-f668-4110-8f34-565930579452&algo_exp_id=deb65f5a-f668-4110-8f34-565930579452-13&pdp_ext_f=%7B%22order%22%3A%22286%22%2C%22eval%22%3A%221%22%2C%22fromPage%22%3A%22search%22%7D&pdp_npi=6%40dis%21USD%213.23%213.23%21%21%2122.96%2122.96%21%402101e9a217590924881287173ee4b9%2112000033663533137%21sea%21US%210%21ABX%211%210%21n_tag%3A-29910%3Bd%3A5ed76ad4%3Bm03_new_user%3A-29895&curPageLogUid=WPY2IRM4n3rB&utparam-url=scene%3Asearch%7Cquery_from%3A%7Cx_object_id%3A1005005589263875%7C_p_origin_prod%3A)



## Pinout (ESP32 → modules)

### SD card:

* *CS → GPIO13*

* *MOSI → GPIO23*

* *MISO → GPIO19*

* *SCK → GPIO18*

* *VCC → 5 V*

* *GND → GND*

### MAX98357A:

* *DIN → GPIO22*

* *BCLK → GPIO26*

* *LRC → GPIO25*

* *VCC → 5 V*

* *GND → GND*

* *Speaker +/– → to your small speaker*

### PCM5102A:

* *DIN → GPIO22*

* *BCK → GPIO26*

* *LRCK → GPIO25*

* *VCC → 5 V*

* *GND → GND*

* *XSMT → GPIO17* (pulled HIGH in code to unmute)

* *FMT → GPIO21* (pulled LOW in code for I²S mode)

Outputs (to mono jack):

* *LROUT → jack tip*

* *AGND → jack sleeve (ground)*

### Buttons:

* *BTN1 → GPIO32*

* *BTN2 → GPIO33*

* *BTN3 → GPIO14*

* *BTN4 → GPIO27*

* *BTN5 → GPIO4*

* *BTN_NEXT → GPIO16*

* *Other leg of each button → GND*

## Power Stuff

### battery → charge → boost → switch → 5 V rail → everything

### LiPo → TP4056

* *LiPo + → B+*

* *LiPo − → B−*

### TP4056 → MT3608 (<ins>SET TO 5V</ins>)

* *TP4056 OUT+ → MT3608 VIN+*

* *TP4056 OUT− → MT3608 VIN− (GND)*

### MT3608 VOUT+ → one of the SPST switch lugs

### MT3608 VOUT- → GND rail (I used a little strip of veroboard to tie all the GND's to) 

### Other SPST switch lug → 5V rail (again I used a little verborboard strip)

### Feed 5V rail to all 5V powered modules

* *ESP32 VIN/5V pin → 5V rail (do not feed the ESP32 3V3 pin)*

* *SD module VCC → 5V rail*

* *MAX98357A VIN → 5V rail*

* *PCM5102A VIN → 5V rail*

### Ground Rail - Tie all grounds together on the GND rail

* *MT3608 OUT−*

* *ESP32 GND*

* *SD GND*

* *MAX98357A GND*

* *PCM5102A GND/AGND*

* *the 6 push buttons*

# Code

```
#include <Arduino.h>
#include <FS.h>
#include <SD.h>
#include <SPI.h>
#include <driver/i2s.h>
#include <string.h>  // for memcmp

// -------- WAV info --------
struct WavInfo {
  uint32_t sampleRate;
  uint32_t dataOffset;
  uint32_t dataSize;
  uint16_t channels;
  uint16_t bits;
};

// -------- Pins --------
#define BTN1     32
#define BTN2     33
#define BTN3     14
#define BTN4     27
#define BTN5     4
#define BTN_NEXT 16

#define SD_CS    13
#define SD_MOSI  23
#define SD_MISO  19
#define SD_SCK   18

#define I2S_BCLK  26
#define I2S_LRCLK 25   // WS/LRCK
#define I2S_DIN   22   // SD / data out

// PCM5102A control (recommended)
#define PCM_XSMT_PIN 17   // XSMT: HIGH = unmute, LOW = mute
#define PCM_FMT_PIN  21   // FMT:  LOW = I2S mode

// weird sounds at power on, probably should tie MAX98357A SD to the same pin for true hardware mute at boot
#define AMP_SD_PIN   PCM_XSMT_PIN

// -------- App config --------
static const int   MAX_BANKS = 10; // BANK0..BANK9
static const char* FILES[5]  = { "BTN1.WAV", "BTN2.WAV", "BTN3.WAV", "BTN4.WAV", "BTN5.WAV" };

// Volume / debounce tuning
static const int      VOL_STEP        = 10;   // % per step
static const uint32_t DEBOUNCE_MS     = 90;   // edge debounce for volume taps
static const uint32_t REPEAT_DELAY_MS = 350;  // hold-to-repeat delay
static const uint32_t REPEAT_RATE_MS  = 110;  // repeat cadence
static const uint32_t NEXT_SOLO_MIN_MS= 40;   // how long NEXT must be held (solo) to count
static const uint32_t BOOT_MUTE_MS    = 3000; // mute time on power-up
static const int      BOOT_VOLUME_PCT = 50;   // default volume after boot mute

static int currentBank = 0;

static inline void pinPullup(uint8_t p){ pinMode(p, INPUT_PULLUP); }
static inline bool pressed(uint8_t p){ return digitalRead(p) == LOW; }
static void waitRelease(uint8_t p){ while(pressed(p)) delay(5); }

static uint8_t pinForIdx(int idx){
  return (idx==0)?BTN1:(idx==1)?BTN2:(idx==2)?BTN3:(idx==3)?BTN4:BTN5;
}

String bankPath(const char* fname){
  char b[64];
  snprintf(b, sizeof(b), "/BANK%d/%s", currentBank, fname);
  return String(b);
}

// -------- WAV parsing --------
bool readWavHeader(File &f, WavInfo &w){
  if(!f) return false;
  uint8_t h[44];
  if(f.read(h, 44) != 44) return false;
  if (memcmp(h, "RIFF", 4) || memcmp(h+8, "WAVE", 4)) return false;
  if (memcmp(h+12, "fmt ", 4)) return false;

  uint16_t audioFmt   = *(uint16_t*)(h+20);
  uint16_t numCh      = *(uint16_t*)(h+22);
  uint32_t sampleRate = *(uint32_t*)(h+24);
  uint16_t bitsPer    = *(uint16_t*)(h+34);

  if (memcmp(h+36, "data", 4)) return false;
  uint32_t dataSize   = *(uint32_t*)(h+40);

  if (audioFmt != 1) return false;       // PCM
  if (bitsPer != 16) return false;       // 16-bit only
  if (numCh != 1 && numCh != 2) return false;

  w.sampleRate = sampleRate;
  w.dataOffset = 44;
  w.dataSize   = dataSize;
  w.channels   = numCh;
  w.bits       = bitsPer;
  return true;
}

// -------- I2S init --------
void i2sInit(uint32_t sampleRate){
  static bool installed = false;

  i2s_config_t cfg = {
    .mode = (i2s_mode_t)(I2S_MODE_MASTER | I2S_MODE_TX),
    .sample_rate = (int)sampleRate,
    .bits_per_sample = I2S_BITS_PER_SAMPLE_16BIT,
    .channel_format = I2S_CHANNEL_FMT_RIGHT_LEFT,    // stereo frames L/R
    .communication_format = I2S_COMM_FORMAT_STAND_I2S,
    .intr_alloc_flags = 0,
    .dma_buf_count = 6,
    .dma_buf_len = 512,
    .use_apll = false,
    .tx_desc_auto_clear = true,
    .fixed_mclk = 0
  };
  i2s_pin_config_t pins = {
    .bck_io_num   = I2S_BCLK,
    .ws_io_num    = I2S_LRCLK,
    .data_out_num = I2S_DIN,
    .data_in_num  = I2S_PIN_NO_CHANGE
  };

  if(!installed){
    i2s_driver_install(I2S_NUM_0, &cfg, 0, NULL);
    i2s_set_pin(I2S_NUM_0, &pins);
    installed = true;
  }
  i2s_set_clk(I2S_NUM_0, (int)sampleRate, I2S_BITS_PER_SAMPLE_16BIT, I2S_CHANNEL_STEREO);
}

// -------- Button helpers --------
int pressedButton(){                 // returns 0..4 or -1
  if (pressed(BTN1)) return 0;
  if (pressed(BTN2)) return 1;
  if (pressed(BTN3)) return 2;
  if (pressed(BTN4)) return 3;
  if (pressed(BTN5)) return 4;
  return -1;
}
int pressedOtherThan(int ignoreIdx){ // returns index of a different pressed button, else -1
  if (ignoreIdx != 0 && pressed(BTN1)) return 0;
  if (ignoreIdx != 1 && pressed(BTN2)) return 1;
  if (ignoreIdx != 2 && pressed(BTN3)) return 2;
  if (ignoreIdx != 3 && pressed(BTN4)) return 3;
  if (ignoreIdx != 4 && pressed(BTN5)) return 4;
  return -1;
}

// -------- Volume control (Q15 fixed-point) --------
volatile uint16_t volQ15 = 32767;  // 100% in Q15
volatile int      volumePercent = 100;

static inline int clampi(int v, int lo, int hi){ return (v<lo)?lo:((v>hi)?hi:v); }
void setVolumePercent(int p){
  p = clampi(p, 0, 100);
  volumePercent = p;
  volQ15 = (uint16_t)((p * 32767L) / 100L);
  Serial.printf("Volume: %d%%\n", volumePercent);
}
void applyVolume(int16_t* s, size_t n){
  uint16_t k = volQ15;
  for (size_t i = 0; i < n; i++){
    s[i] = (int16_t)(((int32_t)s[i] * k) >> 15);
  }
}

// -------- “NEXT chord” handler: volume + bank + stop --------
volatile bool stopRequested = false;
// NEW: simple latch to swallow bank change if ANY chord action happened this hold
volatile bool chordActionHappened = false;

struct VolChordState {
  bool     nextActive   = false;  // NEXT is currently held
  bool     didVolume    = false;  // volume was changed during this hold
  uint32_t nextDownMs   = 0;      // when NEXT was pressed

  bool prevNEXT = false;
  bool prevB1   = false;
  bool prevB5   = false;
  bool prevB3   = false;

  // per-button debounce/auto-repeat
  uint32_t lastEdgeB1 = 0, lastEdgeB5 = 0;
  bool     repArmedB1 = false, repArmedB5 = false;
  uint32_t repStartMsB1 = 0, repStartMsB5 = 0, repLastMsB1 = 0, repLastMsB5 = 0;

} volChord;

void handleNextChord(bool inPlayback, bool &suppressTriggers){
  bool n  = pressed(BTN_NEXT);
  bool b1 = pressed(BTN1);
  bool b3 = pressed(BTN3);   // STOP shortcut when NEXT held
  bool b5 = pressed(BTN5);

  uint32_t now = millis();

  // Edge: NEXT pressed -> enter chord
  if (n && !volChord.prevNEXT) {
    volChord.nextActive = true;
    volChord.didVolume  = false;
    volChord.nextDownMs = now;
    volChord.repArmedB1 = volChord.repArmedB5 = false;
    chordActionHappened = false;       // clear at the start of every NEXT hold
  }

  if (volChord.nextActive && n) {
    // ---- STOP: NEXT + BTN3 tap ----
    if (b3 && !volChord.prevB3) {
      stopRequested = true;                   // request stop
      suppressTriggers = true;                // don't trigger samples during chord
      chordActionHappened = true;             // mark that a chord action happened
    }

    // ---- Volume: NEXT + BTN1/BTN5 ----
    // debounced edges
    if (b1 && !volChord.prevB1 && (now - volChord.lastEdgeB1) > DEBOUNCE_MS) {
      setVolumePercent(volumePercent - VOL_STEP);
      volChord.didVolume = true;
      volChord.lastEdgeB1 = now;
      volChord.repArmedB1 = true; volChord.repStartMsB1 = volChord.repLastMsB1 = now;
      chordActionHappened = true;
    }
    if (b5 && !volChord.prevB5 && (now - volChord.lastEdgeB5) > DEBOUNCE_MS) {
      setVolumePercent(volumePercent + VOL_STEP);
      volChord.didVolume = true;
      volChord.lastEdgeB5 = now;
      volChord.repArmedB5 = true; volChord.repStartMsB5 = volChord.repLastMsB5 = now;
      chordActionHappened = true;
    }

    // auto-repeat after delay
    if (b1 && volChord.repArmedB1) {
      if ((now - volChord.repStartMsB1) > REPEAT_DELAY_MS && (now - volChord.repLastMsB1) > REPEAT_RATE_MS) {
        setVolumePercent(volumePercent - VOL_STEP);
        volChord.didVolume = true;
        volChord.repLastMsB1 = now;
        chordActionHappened = true;
      }
    }
    if (b5 && volChord.repArmedB5) {
      if ((now - volChord.repStartMsB5) > REPEAT_DELAY_MS && (now - volChord.repLastMsB5) > REPEAT_RATE_MS) {
        setVolumePercent(volumePercent + VOL_STEP);
        volChord.didVolume = true;
        volChord.repLastMsB5 = now;
        chordActionHappened = true;
      }
    }

    // while in chord, never trigger samples
    suppressTriggers = true;
  }

  // save last states
  volChord.prevNEXT = n;
  volChord.prevB1   = b1;
  volChord.prevB3   = b3;
  volChord.prevB5   = b5;
}

// -------- Playback (preemptible + soft stop) --------
volatile bool stopPlayback = false;
volatile int  preemptReason = 0; // 0=none, 1=other button, 2=retrigger same, 3=NEXT+BTN3 stop

static void softStop(){
  static int16_t z[256] = {0};       // tiny zero burst avoids click
  size_t dump;
  i2s_write(I2S_NUM_0, z, sizeof(z), &dump, 10);
  i2s_zero_dma_buffer(I2S_NUM_0);
}

void playWav(const String& path, int trigIdx){
  File f = SD.open(path, FILE_READ);
  if (!f) { Serial.printf("Open failed: %s\n", path.c_str()); return; }

  WavInfo w;
  if (!readWavHeader(f, w)) {
    Serial.printf("Bad WAV: %s (need 16-bit PCM mono/stereo)\n", path.c_str());
    f.close(); return;
  }

  i2sInit(w.sampleRate);
  f.seek(w.dataOffset);
  stopPlayback  = false;
  preemptReason = 0;

  static uint8_t  buf[2048];       // raw read buffer (bytes)
  static int16_t  stereo[2048];    // temp out buffer (1024 stereo frames)
  const size_t    stereoCapFrames = sizeof(stereo) / (2 * sizeof(int16_t));
  uint32_t remain = w.dataSize;

  const uint8_t trigPin = pinForIdx(trigIdx);
  bool prevSamePressed  = pressed(trigPin);

  while (remain > 0) {
    // Let chord work during playback
    bool suppressTrig = false;
    handleNextChord(/*inPlayback=*/true, suppressTrig);

    if (stopRequested) { preemptReason = 3; stopPlayback = true; break; }

    // preempt if a *different* button is pressed
    if (pressedOtherThan(trigIdx) != -1) { preemptReason = 1; stopPlayback = true; break; }

    // retrigger if same button gets a new press edge
    bool sameNow = pressed(trigPin);
    if (sameNow && !prevSamePressed) { preemptReason = 2; stopPlayback = true; break; }
    prevSamePressed = sameNow;

    // read a chunk
    size_t n = f.read(buf, min<uint32_t>(sizeof(buf), remain));
    if (n == 0) break;

    // make a mono view of the buffer
    int16_t* s       = (int16_t*)buf;
    size_t   monoSamples = 0;
    if (w.channels == 2) {
      size_t samples = n / 2;       // total 16-bit samples
      size_t frames  = samples / 2; // stereo frames
      for (size_t i = 0; i < frames; i++) {
        int32_t L = s[2*i], R = s[2*i+1];
        s[i] = (int16_t)((L + R) >> 1);
      }
      monoSamples = frames;
    } else {
      monoSamples = n / 2;          // 16-bit mono
    }

    // apply volume (to both speaker amp and line-out)
    applyVolume(s, monoSamples);

    // duplicate mono -> interleaved stereo (L,R,L,R,...)
    size_t samplesLeft = monoSamples, offset = 0;
    while (samplesLeft > 0) {
      size_t framesToWrite = min(samplesLeft, stereoCapFrames);
      for (size_t i = 0; i < framesToWrite; i++) {
        int16_t m = s[offset + i];
        stereo[2*i]     = m;   // Left
        stereo[2*i + 1] = m;   // Right
      }
      size_t outBytes = framesToWrite * 2 * sizeof(int16_t);
      size_t written;
      i2s_write(I2S_NUM_0, stereo, outBytes, &written, portMAX_DELAY);

      offset      += framesToWrite;
      samplesLeft -= framesToWrite;
    }

    remain -= n;
    if ((remain & 0x3FFF) == 0) yield();
  }

  if (stopPlayback) softStop();
  f.close();
}

// -------- Setup/Loop --------
void setup(){
  Serial.begin(115200);

  // hardware mute both outputs at boot (kills switch-on noise.. hopefully, maybe?)
  pinMode(PCM_XSMT_PIN, OUTPUT);
  digitalWrite(PCM_XSMT_PIN, LOW);      // mute DAC
  pinMode(AMP_SD_PIN, OUTPUT);
  digitalWrite(AMP_SD_PIN, LOW);        // shutdown amp (if wired)

  pinMode(PCM_FMT_PIN, OUTPUT);
  digitalWrite(PCM_FMT_PIN, LOW);       // I2S mode

  pinPullup(BTN1); pinPullup(BTN2); pinPullup(BTN3);
  pinPullup(BTN4); pinPullup(BTN5); pinPullup(BTN_NEXT);

  SPI.begin(SD_SCK, SD_MISO, SD_MOSI, SD_CS);
  Serial.println("Probing SD...");
  if (SD.begin(SD_CS)) {
    Serial.println("SD OK (default).");
  } else if (SD.begin(SD_CS, SPI, 10000000)) {
    Serial.println("SD OK (10MHz).");
  } else if (SD.begin(SD_CS, SPI, 4000000)) {
    Serial.println("SD OK (4MHz).");
  } else if (SD.begin(SD_CS, SPI, 1000000)) {
    Serial.println("SD OK (1MHz).");
  } else {
    Serial.println("SD init failed at all speeds.");
    while(1) delay(1000);
  }

  i2sInit(44100);

  // ---- BOOT MUTE SEQUENCE ----
  setVolumePercent(0);                 // software mute (also quiets MAX98357A)
  delay(BOOT_MUTE_MS);                 // quiet window during power-up hash
  setVolumePercent(BOOT_VOLUME_PCT);   // default volume %
  digitalWrite(PCM_XSMT_PIN, HIGH);    // unmute DAC
  digitalWrite(AMP_SD_PIN, HIGH);      // enable amp

  Serial.println("Noise Box 2.0 ready (folders: /BANK0..9, files: BTN1..BTN5.WAV)");
}

void loop(){
  bool suppressTriggers = false;

  // update chord state (idle context)
  handleNextChord(/*inPlayback=*/false, suppressTriggers);

  // decide bank change only on NEXT release, and only if no chord action occurred
  static bool lastNext = false;
  bool n = pressed(BTN_NEXT);
  if (!n && lastNext) {
    bool longEnough = (millis() - volChord.nextDownMs) >= NEXT_SOLO_MIN_MS;
    if (!chordActionHappened && longEnough) {
      currentBank = (currentBank + 1) % MAX_BANKS;
      Serial.printf("Bank -> %d\n", currentBank);
    }
    chordActionHappened = false;   // clear latch after release
  }
  lastNext = n;

  // handle STOP request (NEXT+BTN3 in idle)
  if (stopRequested) {
    stopRequested = false;
    stopPlayback  = true;
    softStop();
  }

  // trigger logic — skip entirely during a NEXT chord
  if (!suppressTriggers) {
    int idx = pressedButton();
    if (idx != -1){
      stopPlayback = true; delay(2);
      const String p = bankPath(FILES[idx]);
      do { preemptReason = 0; playWav(p, idx); } while (preemptReason == 2);
      waitRelease(pinForIdx(idx));
    }
  }
}

```

# Micro SD Card Folder Structure

* Create 10 folders, BANK0 through BANK10

* In each folder put your 5 wav files called BTN1 through BTN5

* WAV's must be:

    - Encoding: PCM (uncompressed)

    - Bit depth: 16-bit only

    - Channels: Mono or Stereo (mono preferred)

      - If stereo, firmware will downmix to mono by averaging left & right

    - Sample rate: Flexible (e.g. 22050 Hz, 32000 Hz, 44100 Hz, 48000 Hz)

    - ESP32 I²S reconfigures to match each file’s sample rate.

    - File headers: Must be standard RIFF/WAV with a 44-byte header.

    - MP3, ADPCM, float WAV, or 24-bit WAV won’t work.

 <img width="312" height="457" alt="Screenshot (49)" src="https://github.com/user-attachments/assets/317dead9-ef09-4368-9587-f4b90fd7490a" />
 <img width="351" height="319" alt="Screenshot (50)" src="https://github.com/user-attachments/assets/b5a929da-0120-4cf1-b4b9-9035b2006cb2" />

 # Enclosure DXF Files included (for laser cutting)

