**2025-2026  Gömülü Sistemler Projesi**
Yasin ÇAÇA 

**1. Proje Konusu**
Raspberry Pi Pico mikrodenetleyicisi kullanılarak; gaz sızıntısı ve ağırlık eşiğini takip eden, bu verileri 7-segment ekran üzerinde gösteren ve alarm durumunda lojik kapılar (XNOR/Flip-Flop) aracılığıyla mekanik bir kilitleme (Servo) gerçekleştiren akıllı bir güvenlik sisteminin tasarlanması. 
**2. Proje Açıklaması**
Bu proje, analog ve dijital sensör verilerini işleyerek harici lojik entegreler üzerinden bir "hafıza ünitesi" (latching alarm) oluşturmayı ve sistemi fiziksel bir çıktıya (servo ve ekran) bağlamayı amaçlamaktadır. Proje kapsamında, lojik kapıların karakteristik özelliklerinden kaynaklanan (XNOR 0-0 durumu) hatalı tetiklemeler yazılımsal filtreleme ile aşılmıştır. 

**Proje, aşağıdaki teknik adımlarla gerçekleştirilmiştir:**
Gerekli Kütüphanelerin İçe Aktarılması: 
machine: Pin, ADC ve PWM modülleriyle donanım kontrolü sağlamak için. 
utime: Sensör okumaları ve ekran tazeleme (multiplexing) sürelerini yönetmek için. 
Donanım ve Pin Tanımlamaları:
7-Segment Ekran: GP0-GP7 arası segmentler, GP8-GP11 arası basamak (digit) kontrolü için atanmıştır.
Sensörler: MQ2 Gaz sensörü GP26 (Analog) üzerinden, HX711 Yük Hücresi ise GP12-GP13 üzerinden tanımlanmıştır.
Lojik Birimler: XNOR kapısı girişleri için GP18-GP19, Flip-Flop saat sinyalleri için GP16-GP17 çıkış olarak yapılandırılmıştır. 
Fonksiyonel Blokların Tanımlanması:
drive_display: 4 haneli ekranın her basamağını sırayla yakarak (multiplexing) metin veya sayı gösterilmesini sağlar.
hx711_read: Yük hücresinden gelen ham veriyi işleyerek kilogram cinsine çevirir. 
pulse: Harici Flip-Flop'ların veriyi işlemesi için temiz saat darbeleri üretir. 
Lojik Kapı ve Karar Mekanizması:
XNOR kapısı, girişleri 0-0 olduğunda (alarm yokken) lojik 1 çıktısı ürettiği için, sistem bu durumu "gerçek alarm" sinyalleriyle (gas_alarm ve weight_alarm) kontrol ederek filtrelemektedir. 
Ana Döngü ve Geri Bildirim: 
Gaz ve ağırlık sınırları sürekli denetlenir. Sensörlerin her ikisi de güvenli bölgedeyse sistem servoyu açık tutar; herhangi bir ihlal durumunda kilitlenerek güvenliği sağlar. 
Normal durumda ağırlık bilgisi, gaz sızıntısı durumunda ise ekranda "GAS" uyarısı gösterilir. 
Alarm tetiklendiğinde Servo motor 90 derece konumuna gelerek güvenlik kilidini aktif eder. 

**3. Proje Kodunun Detaylı Açıklaması**
from machine import Pin, ADC, PWM
import utime

# --- Ayarlar ---
GAS_ADC_THRESHOLD = 25000  
WEIGHT_THRESHOLD_KG = 10   
CAL_FACTOR = 210.0         

# --- Pin Tanımlamaları ---
seg_pins = [Pin(i, Pin.OUT) for i in range(8)]   
dig_pins = [Pin(i, Pin.OUT) for i in range(8, 12)] 

mq2_ao = ADC(Pin(26))
mq2_do = Pin(15, Pin.IN)
hx_dt = Pin(12, Pin.IN)
hx_sck = Pin(13, Pin.OUT)

servo = PWM(Pin(14))
servo.freq(50)

logic_a = Pin(18, Pin.OUT)   
logic_b = Pin(19, Pin.OUT)   
ff_clk = Pin(16, Pin.OUT)    
dsr_clk = Pin(17, Pin.OUT)   
dsr_q = Pin(20, Pin.IN)      

# --- Karakter Seti (0=Yanar, 1=Söner) ---
CHARS = {
    '0': [0,0,0,0,0,0,1,1], '1': [1,0,0,1,1,1,1,1],
    '2': [0,0,1,0,0,1,0,1], '3': [0,0,0,0,1,1,0,1],
    '4': [1,0,0,1,1,0,0,1], '5': [0,1,0,0,1,0,0,1],
    '6': [0,1,0,0,0,0,0,1], '7': [0,0,0,1,1,1,1,1],
    '8': [0,0,0,0,0,0,0,1], '9': [0,0,0,0,1,0,0,1],
    'G': [0,1,0,0,0,0,1,1], 'A': [0,0,0,1,0,0,0,1],
    'S': [0,1,0,0,1,0,0,1], ' ': [1,1,1,1,1,1,1,1],
    '-': [1,1,1,1,1,1,0,1], 
}

def drive_display(text):
    s_text = str(text)
    while len(s_text) < 4: s_text = " " + s_text
    s_text = s_text[:4]
    for i in range(4):
        char = s_text[i]
        pattern = CHARS.get(char, CHARS[' '])
        for p, val in zip(seg_pins, pattern): p.value(val)
        dig_pins[i].value(1)
        utime.sleep_us(1500) 
        dig_pins[i].value(0)

def hx711_read():
    if hx_dt.value() == 1: return None 
    value = 0
    for _ in range(24):
        hx_sck.value(1); utime.sleep_us(1)
        value = (value << 1) | hx_dt.value()
        hx_sck.value(0); utime.sleep_us(1)
    hx_sck.value(1); utime.sleep_us(1); hx_sck.value(0)
    if value & 0x800000: value -= 1 << 24
    return value

def pulse(pin):
    pin.value(1); utime.sleep_us(10); pin.value(0)

def set_servo(angle):
    duty = int(((angle / 180 * 2000) + 500) / 20000 * 65535)
    servo.duty_u16(duty)

# --- Başlangıç ---
print("Sistem baslatiliyor...")
for p in dig_pins: p.value(0)
set_servo(0)

offset = 0 
print("Dara aliniyor, lutfen bekleyin...")
for _ in range(50):
    drive_display("----")
    val = hx711_read()
    if val is not None:
        offset = val
        break
    utime.sleep_ms(10)

# Latch Temizliği
logic_a.value(0); logic_b.value(0)
pulse(ff_clk); pulse(dsr_clk)

# --- Ana Döngü ---
current_weight = 0
while True:
    gas_val = mq2_ao.read_u16()
    raw_weight = hx711_read()
    if raw_weight is not None:
        current_weight = max(0, (raw_weight - offset) / CAL_FACTOR)

    gas_alarm = 1 if (gas_val > GAS_ADC_THRESHOLD or mq2_do.value() == 0) else 0
    weight_alarm = 1 if current_weight >= WEIGHT_THRESHOLD_KG else 0
    
    logic_a.value(gas_alarm)
    logic_b.value(weight_alarm)
    pulse(ff_clk); pulse(dsr_clk)
    
    latched = dsr_q.value()
    
    if gas_alarm:
        display_val = "GAS "; set_servo(90)
    elif weight_alarm:
        display_val = str(int(current_weight)); set_servo(90)
    elif (gas_alarm == 0 and weight_alarm == 0):
        display_val = str(int(current_weight)); set_servo(0)
    else:
        display_val = str(int(current_weight))
        if latched and (gas_alarm or weight_alarm): set_servo(90)

    for _ in range(15): drive_display(display_val)
**4. Sonuç**
Bu proje, Raspberry Pi Pico’nun hem analog sensör verilerini hem de harici dijital mantık devrelerini eşzamanlı olarak yönetebileceğini kanıtlamıştır. XNOR ve Flip-Flop entegrelerinin kullanımı, yazılımsal kararların donanımsal bir güvenlikle desteklenmesini sağlamış; gaz ve ağırlık gibi kritik parametrelerin takibi başarıyla gerçekleştirilmiştir. 
Proje Wokwi URL’si: **https://wokwi.com/projects/462483078489705473**
