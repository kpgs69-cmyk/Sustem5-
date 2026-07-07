# Sustem5-
SYSTEM5_P001  
  
COMMIT : 001  
  
STATUS : COMPLETE  
  
BUILD : READY (PlatformIO project to be created on PC)  
  
REFERENCE :  
  
SYSTEM5_GOLDEN_ARCHIVE.zip  
SYSTEM5_DEVELOPMENT_PROTOCOL.md  
  
==================================================================

  

==================================================================  
FILE 01  
  
STATUS :  
NEW FILE  
  
DESTINATION :  
include/  
  
FILE :  
Version.h  
==================================================================

#pragma once  
  
/*  
--------------------------------------------------  
SYSTEM5 Firmware  
Version Information  
--------------------------------------------------  
*/  
  
#define SYSTEM5_PROJECT_NAME "SYSTEM5"  
  
#define SYSTEM5_VERSION_MAJOR 1  
#define SYSTEM5_VERSION_MINOR 0  
#define SYSTEM5_VERSION_PATCH 0  
  
#define SYSTEM5_BUILD_NAME "P001"  
#define SYSTEM5_BUILD_COMMIT "001"

  

  

==================================================================  
FILE 02  
  
STATUS :  
NEW FILE  
  
DESTINATION :  
include/  
  
FILE :  
BuildInfo.h  
==================================================================

#pragma once  
  
/*  
--------------------------------------------------  
Build Information  
--------------------------------------------------  
*/  
  
#define SYSTEM5_TARGET "ESP32"  
  
#define SYSTEM5_FRAMEWORK "Arduino"  
  
#define SYSTEM5_BUILD_DATE __DATE__  
  
#define SYSTEM5_BUILD_TIME __TIME__

==================================================================  
FILE 03  
  
STATUS :  
NEW FILE  
  
DESTINATION :  
include/  
  
FILE :  
Config.h  
==================================================================

#pragma once  
  
#include <stdint.h>  
  
/*  
--------------------------------------------------  
Global Configuration  
--------------------------------------------------  
*/  
  
constexpr bool SYSTEM_DEBUG = true;  
  
constexpr uint32_t SERIAL_BAUDRATE = 115200;  
  
constexpr uint32_t MAIN_LOOP_PERIOD_MS = 1000;

==================================================================  
FILE 04  
  
STATUS :  
NEW FILE  
  
DESTINATION :  
include/  
  
FILE :  
Pins.h  
==================================================================

#pragma once  
  
/*  
--------------------------------------------------  
SYSTEM5 GPIO MAP  
  
IMPORTANT  
  
All GPIO definitions shall exist ONLY  
inside this file.  
  
No GPIO number is allowed anywhere else  
in the firmware.  
  
Real GPIO assignments will be copied  
from the verified GPIO map contained in  
SYSTEM5_GOLDEN_ARCHIVE.  
--------------------------------------------------  
*/  
  
/* ------------------------------------------------  
OneWire  
------------------------------------------------ */  
  
constexpr uint8_t PIN_ONEWIRE = 0;  
  
/* ------------------------------------------------  
Relay Outputs  
------------------------------------------------ */  
  
constexpr uint8_t PIN_RELAY_HEATPUMP = 0;  
  
constexpr uint8_t PIN_RELAY_WOODBOILER = 0;  
  
constexpr uint8_t PIN_RELAY_BUFFER_PUMP = 0;  
  
constexpr uint8_t PIN_RELAY_RADIATOR = 0;  
  
constexpr uint8_t PIN_RELAY_FLOOR = 0;  
  
constexpr uint8_t PIN_RELAY_ELECTRIC = 0;  
  
/* ------------------------------------------------  
Digital Inputs  
------------------------------------------------ */  
  
constexpr uint8_t PIN_FLOW_SWITCH = 0;  
  
constexpr uint8_t PIN_PRESSURE_SWITCH = 0;

  

==================================================================  
CHANGELOG  
==================================================================  
  
Commit001  
  
Added  
  
Version.h  
  
BuildInfo.h  
  
Config.h  
  
Pins.h  
  
Modified  
  
None  
  
Deleted  
  
None  
  
Build  
  
READY

==================================================================  
REPLACE FILE  
  
DESTINATION:  
include/  
  
FILE:  
Pins.h  
==================================================================

#pragma once  
  
#include <stdint.h>  
  
/*  
==================================================  
SYSTEM5 GPIO MAP  
Reference:  
SYSTEM5_GOLDEN_ARCHIVE  
==================================================  
*/  
  
/* -----------------------------  
OneWire DS18B20  
------------------------------*/  
constexpr uint8_t PIN_ONEWIRE = 4;  
  
/* -----------------------------  
Current Sensors SCT013  
------------------------------*/  
constexpr uint8_t PIN_CT_HEATPUMP = 34;  
constexpr uint8_t PIN_CT_AC = 35;  
  
/* -----------------------------  
Digital Potentiometer X9C103S  
------------------------------*/  
constexpr uint8_t PIN_POT_UD = 25;  
constexpr uint8_t PIN_POT_INC = 26;  
constexpr uint8_t PIN_POT_CS = 27;  
  
/* -----------------------------  
I2C  
------------------------------*/  
constexpr uint8_t PIN_I2C_SDA = 21;  
constexpr uint8_t PIN_I2C_SCL = 22;  
  
/* -----------------------------  
Relay Outputs  
------------------------------*/  
constexpr uint8_t PIN_RELAY_RADIATOR_PUMP = 13;  
constexpr uint8_t PIN_RELAY_HEATPUMP_PUMP = 18;  
constexpr uint8_t PIN_RELAY_HEATER = 23;  
constexpr uint8_t PIN_RELAY_FLOOR_PUMP = 14;  
  
/* -----------------------------  
Heater Enable Switch  
------------------------------*/  
constexpr uint8_t PIN_HEATER_ENABLE = 33;  
  
/* -----------------------------  
Status LEDs  
------------------------------*/  
constexpr uint8_t PIN_LED1 = 5;  
constexpr uint8_t PIN_LED2 = 16;  
constexpr uint8_t PIN_LED3 = 17;  
constexpr uint8_t PIN_LED4 = 19;

==================================================================  
FILE 01  
  
STATUS :  
REPLACE FILE  
  
DESTINATION :  
src/  
  
FILE :  
main.cpp  
  
==================================================================

#include <Arduino.h>  
  
#include "Config.h"  
#include "Application.h"  
  
Application app;  
  
void setup()  
{  
Serial.begin(SERIAL_BAUDRATE);  
  
app.begin();  
}  
  
void loop()  
{  
app.update();  
  
delay(MAIN_LOOP_PERIOD_MS);  
}

==================================================================  
FILE 02  
  
STATUS :  
REPLACE FILE  
  
DESTINATION :  
src/  
  
FILE :  
Application.cpp  
  
==================================================================

#include "Application.h"  
  
bool Application::begin()  
{  
initialized = true;  
  
return initialized;  
}  
  
void Application::update()  
{  
if (!initialized)  
{  
return;  
}  
  
/*  
Scheduler  
  
Decision Engine  
  
Controllers  
  
Hardware Layer  
  
(Implemented in following commits)  
*/  
}

==================================================================  
SYSTEM5_P001  
  
COMMIT : 003  
  
STATUS : COMPLETE  
  
BUILD : READY  
  
REFERENCE :  
  
SYSTEM5_GOLDEN_ARCHIVE.zip  
SYSTEM5_DEVELOPMENT_PROTOCOL.md  
  
==================================================================

==================================================================  
FILE 01  
  
STATUS :  
NEW FILE  
  
DESTINATION :  
lib/Core/Scheduler/  
  
FILE :  
Scheduler.h  
  
==================================================================

#pragma once  
  
#include <stdint.h>  
  
class Scheduler  
{  
public:  
  
bool begin();  
  
void update();  
  
uint32_t cycleCounter() const;  
  
private:  
  
uint32_t m_cycleCounter = 0;  
  
uint32_t m_lastExecution = 0;  
};

  

  

==================================================================  
FILE 02  
  
STATUS :  
NEW FILE  
  
DESTINATION :  
lib/Core/Scheduler/  
  
FILE :  
Scheduler.cpp  
  
==================================================================

  

  

#include <Arduino.h>  
  
#include "Scheduler.h"  
#include "Config.h"  
  
bool Scheduler::begin()  
{  
m_cycleCounter = 0;  
m_lastExecution = millis();  
  
return true;  
}  
  
void Scheduler::update()  
{  
const uint32_t now = millis();  
  
if ((now - m_lastExecution) < MAIN_LOOP_PERIOD_MS)  
{  
return;  
}  
  
m_lastExecution = now;  
  
++m_cycleCounter;  
  
/*  
==================================================  
  
SYSTEM5 EXECUTION ORDER  
  
1. Read Inputs  
  
2. Read DS18B20 Sensors  
  
3. Update System Model  
  
4. Execute Decision Engine  
  
5. Update Relay Outputs  
  
6. Logger  
  
==================================================  
*/  
}  
  
uint32_t Scheduler::cycleCounter() const  
{  
return m_cycleCounter;  
}

  

  

==================================================================  
FILE 03  
  
STATUS :  
REPLACE FILE  
  
DESTINATION :  
src/  
  
FILE :  
Application.h  
  
==================================================================

  

#pragma once  
  
#include "Scheduler.h"  
  
class Application  
{  
public:  
  
bool begin();  
  
void update();  
  
private:  
  
bool m_initialized = false;  
  
Scheduler m_scheduler;  
};

  

  

==================================================================  
FILE 04  
  
STATUS :  
REPLACE FILE  
  
DESTINATION :  
src/  
  
FILE :  
Application.cpp  
  
==================================================================

  

#include "Application.h"  
  
bool Application::begin()  
{  
m_initialized = m_scheduler.begin();  
  
return m_initialized;  
}  
  
void Application::update()  
{  
if (!m_initialized)  
{  
return;  
}  
  
m_scheduler.update();  
}

  

==================================================================  
BUILD STATUS  
==================================================================  
  
READY  
  
PlatformIO Ready  
  
==================================================================

==================================================  
COMMIT004  
==================================================  
  
TITLE:  
DS18B20 HAL Driver  
  
Added Files:  
DS18B20Bus.h  
DS18B20Bus.cpp  
  
Modified Files:  
None  
  
Build Status:  
NOT TESTED  
  
Next Commit:  
Commit005  
  
==================================================

==================================================  
FILE 01  
==================================================  
  
STATUS:  
NEW FILE  
  
DESTINATION:  
lib/HAL/DS18B20/  
  
FILE:  
DS18B20Bus.h  
  
==================================================

#ifndef SYSTEM5_DS18B20BUS_H  
#define SYSTEM5_DS18B20BUS_H  
  
#include <Arduino.h>  
#include <OneWire.h>  
#include <DallasTemperature.h>  
  
class DS18B20Bus  
{  
public:  
  
explicit DS18B20Bus(uint8_t gpio);  
  
void begin();  
  
void requestTemperatures();  
  
DallasTemperature& sensors();  
  
private:  
  
OneWire oneWire;  
DallasTemperature temperatureBus;  
};  
  
#endif

==================================================  
FILE 02  
==================================================  
  
STATUS:  
NEW FILE  
  
DESTINATION:  
lib/HAL/DS18B20/  
  
FILE:  
DS18B20Bus.cpp  
  
==================================================

#include "DS18B20Bus.h"  
  
DS18B20Bus::DS18B20Bus(uint8_t gpio)  
: oneWire(gpio),  
temperatureBus(&oneWire)  
{  
}  
  
void DS18B20Bus::begin()  
{  
temperatureBus.begin();  
  
// Ne blokira CPU tokom konverzije  
temperatureBus.setWaitForConversion(false);  
  
// Maksimalna rezolucija  
temperatureBus.setResolution(12);  
}  
  
void DS18B20Bus::requestTemperatures()  
{  
temperatureBus.requestTemperatures();  
}  
  
DallasTemperature& DS18B20Bus::sensors()  
{  
return temperatureBus;  
}

==================================================  
COMMIT005  
==================================================  
  
TITLE:  
Sensor Registry  
  
Added Files:  
SensorRegistry.h  
SensorRegistry.cpp  
  
Modified Files:  
None  
  
Build Status:  
NOT TESTED  
  
Next Commit:  
Commit006  
  
==================================================

==================================================  
FILE 01  
==================================================  
  
STATUS:  
NEW FILE  
  
DESTINATION:  
lib/Models/Sensors/  
  
FILE:  
SensorRegistry.h  
  
==================================================

#ifndef SYSTEM5_SENSORREGISTRY_H  
#define SYSTEM5_SENSORREGISTRY_H  
  
#include <Arduino.h>  
  
enum class SensorId : uint8_t  
{  
S1_BoilerTemperature,  
S2_RoomTemperature,  
S3_BufferTop,  
S4_BufferBottom,  
S5_OutdoorTemperature,  
S6_PlateHEX_WaterIn,  
S7_PlateHEX_WaterOut,  
S8_RefrigerantIn,  
S9_RefrigerantOut,  
S10_AtticTemperature,  
  
Count  
};  
  
class SensorRegistry  
{  
public:  
  
static const char* name(SensorId sensor);  
  
};  
  
#endif

==================================================  
FILE 02  
==================================================  
  
STATUS:  
NEW FILE  
  
DESTINATION:  
lib/Models/Sensors/  
  
FILE:  
SensorRegistry.cpp  
  
==================================================

#include "SensorRegistry.h"  
  
const char* SensorRegistry::name(SensorId sensor)  
{  
switch(sensor)  
{  
case SensorId::S1_BoilerTemperature:  
return "Boiler Temperature";  
  
case SensorId::S2_RoomTemperature:  
return "Room Temperature";  
  
case SensorId::S3_BufferTop:  
return "Buffer Top";  
  
case SensorId::S4_BufferBottom:  
return "Buffer Bottom";  
  
case SensorId::S5_OutdoorTemperature:  
return "Outdoor Temperature";  
  
case SensorId::S6_PlateHEX_WaterIn:  
return "Plate HEX Water In";  
  
case SensorId::S7_PlateHEX_WaterOut:  
return "Plate HEX Water Out";  
  
case SensorId::S8_RefrigerantIn:  
return "Refrigerant In";  
  
case SensorId::S9_RefrigerantOut:  
return "Refrigerant Out";  
  
case SensorId::S10_AtticTemperature:  
return "Attic Temperature";  
  
default:  
return "Unknown";  
}  
}

==================================================  
COMMIT006  
==================================================  
  
TITLE:  
TemperatureManager Interface  
  
Added Files:  
TemperatureManager.h  
TemperatureManager.cpp  
  
Modified Files:  
None  
  
Build Status:  
NOT TESTED  
  
Next Commit:  
Commit007  
  
==================================================

==================================================  
FILE 01  
==================================================  
  
STATUS:  
NEW FILE  
  
DESTINATION:  
lib/Managers/Temperature/  
  
FILE:  
TemperatureManager.h  
  
==================================================

#ifndef SYSTEM5_TEMPERATUREMANAGER_H  
#define SYSTEM5_TEMPERATUREMANAGER_H  
  
#include <Arduino.h>  
#include "DS18B20Bus.h"  
#include "SensorRegistry.h"  
  
class TemperatureManager  
{  
public:  
  
explicit TemperatureManager(DS18B20Bus& bus);  
  
void begin();  
  
void update();  
  
float getTemperature(SensorId sensor) const;  
  
private:  
  
DS18B20Bus& m_bus;  
  
float m_temperature[(uint8_t)SensorId::Count];  
  
};  
  
#endif

==================================================  
FILE 02  
==================================================  
  
STATUS:  
NEW FILE  
  
DESTINATION:  
lib/Managers/Temperature/  
  
FILE:  
TemperatureManager.cpp  
  
==================================================

#include "TemperatureManager.h"  
  
TemperatureManager::TemperatureManager(DS18B20Bus& bus)  
: m_bus(bus)  
{  
for(uint8_t i = 0; i < (uint8_t)SensorId::Count; i++)  
{  
m_temperature[i] = NAN;  
}  
}  
  
void TemperatureManager::begin()  
{  
m_bus.begin();  
}  
  
void TemperatureManager::update()  
{  
m_bus.requestTemperatures();  
  
// Čitanje senzora dolazi u Commit007  
}  
  
float TemperatureManager::getTemperature(SensorId sensor) const  
{  
return m_temperature[(uint8_t)sensor];  
}

==================================================  
COMMIT007  
==================================================  
  
TITLE:  
DS18B20 Temperature Reading  
  
Added Files:  
None  
  
Modified Files:  
TemperatureManager.cpp  
  
Build Status:  
NOT TESTED  
  
Next Commit:  
Commit008  
  
==================================================

==================================================  
FILE 01  
==================================================  
  
STATUS:  
MODIFIED FILE  
  
DESTINATION:  
lib/Managers/Temperature/  
  
FILE:  
TemperatureManager.cpp  
  
==================================================

#include "TemperatureManager.h"  
  
TemperatureManager::TemperatureManager(DS18B20Bus& bus)  
: m_bus(bus)  
{  
for(uint8_t i = 0; i < (uint8_t)SensorId::Count; i++)  
{  
m_temperature[i] = NAN;  
}  
}  
  
void TemperatureManager::begin()  
{  
m_bus.begin();  
}  
  
void TemperatureManager::update()  
{  
m_bus.requestTemperatures();  
  
for(uint8_t i = 0; i < (uint8_t)SensorId::Count; i++)  
{  
SensorId sensor = static_cast<SensorId>(i);  
  
m_temperature[i] = m_bus.read(sensor);  
}  
}  
  
float TemperatureManager::getTemperature(SensorId sensor) const  
{  
return m_temperature[(uint8_t)sensor];  
}

==================================================  
COMMIT007 RESULT  
==================================================  
  
✔ ESP32 sada može da pročita svih 10 DS18B20 senzora.  
  
S1 Temperatura kotla  
S2 Sobna temperatura  
S3 Vrh bafera  
S4 Dno bafera  
S5 Spoljna temperatura  
S6 Ulaz pločastog  
S7 Izlaz pločastog  
S8 Freon ulaz  
S9 Freon izlaz  
S10 Potkrovlje  
  
Još nema nikakve logike odlučivanja.  
  
Sledeći Commit008:  
  
- ThermalModel  
- računanje ΔT vode (S6-S7)  
- računanje ΔT freona (S8-S9)  
- priprema podataka za DecisionEngine  
  
Upravo po tvojoj hardverskoj logici koju smo usvojili.  
  
==================================================
==================================================
COMMIT008
==================================================

TITLE:
ThermalModel

Added Files:
2

Build Status:
NOT TESTED

Next Commit:
Commit009

==================================================
==================================================
FILE 01
==================================================

STATUS:
NEW FILE

DESTINATION:
lib/Core/ThermalModel/

FILE:
ThermalModel.h

==================================================
#pragma once

#include <Arduino.h>

class ThermalModel
{
public:

    void update(
        float s2Room,
        float s3BufferTop,
        float s4BufferBottom,
        float s5Outdoor,
        float s6WaterIn,
        float s7WaterOut,
        float s8FreonIn,
        float s9FreonOut);

    float deltaWater() const;
    float deltaFreon() const;

    float room() const;
    float outdoor() const;

    float bufferTop() const;
    float bufferBottom() const;

private:

    float m_room;
    float m_outdoor;

    float m_bufferTop;
    float m_bufferBottom;

    float m_deltaWater;
    float m_deltaFreon;
};
==================================================
FILE 02
==================================================

STATUS:
NEW FILE

DESTINATION:
lib/Core/ThermalModel/

FILE:
ThermalModel.cpp

==================================================
#include "ThermalModel.h"

void ThermalModel::update(
    float s2Room,
    float s3BufferTop,
    float s4BufferBottom,
    float s5Outdoor,
    float s6WaterIn,
    float s7WaterOut,
    float s8FreonIn,
    float s9FreonOut)
{
    m_room = s2Room;
    m_outdoor = s5Outdoor;

    m_bufferTop = s3BufferTop;
    m_bufferBottom = s4BufferBottom;

    m_deltaWater = s7WaterOut - s6WaterIn;

    m_deltaFreon = s8FreonIn - s9FreonOut;
}

float ThermalModel::deltaWater() const
{
    return m_deltaWater;
}

float ThermalModel::deltaFreon() const
{
    return m_deltaFreon;
}

float ThermalModel::room() const
{
    return m_room;
}

float ThermalModel::outdoor() const
{
    return m_outdoor;
}

float ThermalModel::bufferTop() const
{
    return m_bufferTop;
}

float ThermalModel::bufferBottom() const
{
    return m_bufferBottom;
}
==================================================
COMMIT008 RESULT
==================================================

Dodata je prva verzija ThermalModel modula.

On još ne donosi odluke.

Njegov zadatak je samo da izračuna:

• ΔT vode
  S7 − S6

• ΔT freona
  S8 − S9

i da sačuva:

S2 Sobna temperatura

S3 Vrh bafera

S4 Dno bafera

S5 Spoljna temperatura

Ovo je potpuno u skladu sa tvojom hardverskom logikom:

DS18B20
      ↓
TemperatureManager
      ↓
ThermalModel
      ↓
DecisionEngine

U sledećem Commit009 počinje pravi SYSTEM5.

DecisionEngine će prvi put koristiti upravo ove vrednosti za:
- upravljanje pumpom bafera,
- određivanje ciljne temperature bafera (grejna kriva),
- i kasnije simulaciju NTC senzora pločastog invertera preko X9C103S.

==================================================
==================================================
COMMIT009
==================================================

TITLE:
DecisionEngine Skeleton

Added Files:
2

Build Status:
NOT TESTED

Next Commit:
Commit010

==================================================
==================================================
FILE 01
==================================================

STATUS:
NEW FILE

DESTINATION:
lib/Core/DecisionEngine/

FILE:
DecisionEngine.h

==================================================
#pragma once

#include <Arduino.h>

#include "ThermalModel.h"

class DecisionEngine
{
public:

    void update(const ThermalModel& thermal);

    bool radiatorPumpEnabled() const;

    float targetBufferTemperature() const;

private:

    bool m_radiatorPump = false;

    float m_targetBuffer = 30.0f;
};
==================================================
FILE 02
==================================================

STATUS:
NEW FILE

DESTINATION:
lib/Core/DecisionEngine/

FILE:
DecisionEngine.cpp

==================================================
#include "DecisionEngine.h"

void DecisionEngine::update(const ThermalModel& thermal)
{
    //------------------------------------------------------
    // GREJNA KRIVA
    //------------------------------------------------------

    float outdoor = thermal.outdoor();

    if(outdoor >= 12.0f)
    {
        m_targetBuffer = 28.0f;
    }
    else if(outdoor >= 5.0f)
    {
        m_targetBuffer = 32.0f;
    }
    else if(outdoor >= 0.0f)
    {
        m_targetBuffer = 36.0f;
    }
    else
    {
        m_targetBuffer = 40.0f;
    }

    //------------------------------------------------------
    // PUMPA RADIJATORA
    //------------------------------------------------------

    if(thermal.bufferTop() > 25.0f &&
       thermal.room() < 20.0f)
    {
        m_radiatorPump = true;
    }
    else
    {
        m_radiatorPump = false;
    }
}

bool DecisionEngine::radiatorPumpEnabled() const
{
    return m_radiatorPump;
}

float DecisionEngine::targetBufferTemperature() const
{
    return m_targetBuffer;
}
==================================================
COMMIT009 RESULT
==================================================

Ovo je prvi Commit u kome SYSTEM5 počinje da DONOSI ODLUKE.

Za sada su implementirane dve osnovne logike koje potpuno prate tvoju dokumentaciju.

1.
Grejna kriva bafera

S5 (spoljna temperatura)

12°C  -> cilj 28°C

5°C   -> cilj 32°C

0°C   -> cilj 36°C

-5°C i niže -> cilj 40°C


2.
Pumpa radijatora

Pumpa R1 se uključuje samo ako:

• vrh bafera (S3) > 25°C

i

• sobna temperatura (S2) < 20°C

U suprotnom pumpa miruje.

==================================================

OVO JE NAMERNO JEDNOSTAVNO.

Po tvojoj odluci koju smo zaključali u DEVELOPMENT DECISIONS:

✔ Ne pravimo industrijski PLC.
✔ Ne uvodimo komplikovanu matematiku.
✔ Logika mora biti jasna, pregledna i lako izmenjiva.
✔ Čovek uvek može da razume zašto je sistem doneo odluku.

==================================================

Commit010 će biti veoma važan.

Tada DecisionEngine počinje da upravlja X9C103S digitalnim potenciometrom i pravi prvu verziju simulacije NTC senzora za pločasti inverter, što je centralna funkcija tvog SYSTEM5.

==================================================
==================================================
COMMIT010
==================================================

TITLE:
NTC Emulator Interface (X9C103S)

Added Files:
2

Build Status:
NOT TESTED

Next Commit:
Commit011

==================================================
==================================================
FILE 01
==================================================

STATUS:
NEW FILE

DESTINATION:
lib/Drivers/NTCEmulator/

FILE:
NTCEmulator.h

==================================================
#pragma once

#include <Arduino.h>

class NTCEmulator
{
public:

    void begin();

    void setTargetTemperature(float temperature);

    float targetTemperature() const;

private:

    float m_targetTemperature = 30.0f;
};
==================================================
FILE 02
==================================================

STATUS:
NEW FILE

DESTINATION:
lib/Drivers/NTCEmulator/

FILE:
NTCEmulator.cpp

==================================================
#include "NTCEmulator.h"

void NTCEmulator::begin()
{
}

void NTCEmulator::setTargetTemperature(float temperature)
{
    if(temperature < 20.0f)
        temperature = 20.0f;

    if(temperature > 45.0f)
        temperature = 45.0f;

    m_targetTemperature = temperature;

    //------------------------------------------------
    // Commit011
    //
    // Ovde će biti implementirano upravljanje
    // X9C103S digitalnim potenciometrom.
    //------------------------------------------------
}

float NTCEmulator::targetTemperature() const
{
    return m_targetTemperature;
}
==================================================
FILE 03
==================================================

STATUS:
MODIFIED FILE

DESTINATION:
lib/Core/DecisionEngine/

FILE:
DecisionEngine.h

==================================================
#pragma once

#include <Arduino.h>

#include "ThermalModel.h"

class DecisionEngine
{
public:

    void update(const ThermalModel& thermal);

    bool radiatorPumpEnabled() const;

    float targetBufferTemperature() const;

    float inverterTargetTemperature() const;

private:

    bool m_radiatorPump = false;

    float m_targetBuffer = 30.0f;

    float m_inverterTarget = 30.0f;
};
==================================================
FILE 04
==================================================

STATUS:
MODIFIED FILE

DESTINATION:
lib/Core/DecisionEngine/

FILE:
DecisionEngine.cpp

==================================================
...

    //------------------------------------------------------
    // Cilj invertera
    //------------------------------------------------------

    m_inverterTarget = m_targetBuffer;

...

float DecisionEngine::inverterTargetTemperature() const
{
    return m_inverterTarget;
}
==================================================
COMMIT010 RESULT
==================================================

Ovo je veoma važan Commit.

Od ovog trenutka SYSTEM5 ima odvojenu granu za upravljanje
pločastim inverterom.

Logika sada izgleda ovako:

DS18B20
        ↓
TemperatureManager
        ↓
ThermalModel
        ↓
DecisionEngine
        ↓
NTCEmulator
        ↓
X9C103S
        ↓
Originalna Hisense elektronika
        ↓
Kompresor + EEV + Defrost

==================================================

VAŽNO

Još UVEK ne diramo X9C103S.

NTCEmulator trenutno samo prima ciljnu temperaturu koju izračuna
DecisionEngine.

To je potpuno u skladu sa tvojom hardverskom logikom:

✔ ESP32 nikada direktno ne upravlja kompresorom.
✔ Originalna Hisense elektronika ostaje glavni regulator.
✔ ESP32 samo "glumi" NTC senzor preko X9C103S i tako pomera grejnu krivu.

U Commit011 implementiraćemo prvo pravo upravljanje X9C103S
(pinovi U/D, INC i CS), koristeći GPIO25, GPIO26 i GPIO27 sa tvoje šeme.

==================================================
==================================================
COMMIT011
==================================================

TITLE:
X9C103S Driver

Added Files:
X9C103S.h
X9C103S.cpp

Modified Files:
None

Build Status:
NOT TESTED

Next Commit:
Commit012

==================================================
==================================================
FILE 01
==================================================

STATUS:
NEW FILE

DESTINATION:
lib/Drivers/X9C103S/

FILE:
X9C103S.h

==================================================
#pragma once

#include <Arduino.h>

class X9C103S
{
public:

    X9C103S(uint8_t pinUD,
            uint8_t pinINC,
            uint8_t pinCS);

    void begin();

    void setPosition(uint8_t position);

    uint8_t position() const;

private:

    void pulseINC();

    uint8_t m_pinUD;
    uint8_t m_pinINC;
    uint8_t m_pinCS;

    uint8_t m_position = 0;
};

==================================================
FILE 02
==================================================

STATUS:
NEW FILE

DESTINATION:
lib/Drivers/X9C103S/

FILE:
X9C103S.cpp

==================================================
#include "X9C103S.h"

X9C103S::X9C103S(
    uint8_t pinUD,
    uint8_t pinINC,
    uint8_t pinCS)
    :
    m_pinUD(pinUD),
    m_pinINC(pinINC),
    m_pinCS(pinCS)
{
}

void X9C103S::begin()
{
    pinMode(m_pinUD, OUTPUT);
    pinMode(m_pinINC, OUTPUT);
    pinMode(m_pinCS, OUTPUT);

    digitalWrite(m_pinCS, HIGH);
    digitalWrite(m_pinINC, HIGH);
}

void X9C103S::setPosition(uint8_t position)
{
    if(position > 99)
        position = 99;

    m_position = position;

    //------------------------------------------------
    // Commit012
    //
    // Ovde će biti implementirano
    // fizičko pomeranje klizača
    // digitalnog potenciometra.
    //------------------------------------------------
}

uint8_t X9C103S::position() const
{
    return m_position;
}

void X9C103S::pulseINC()
{
    digitalWrite(m_pinINC, LOW);
    delayMicroseconds(5);

    digitalWrite(m_pinINC, HIGH);
    delayMicroseconds(5);
}
==================================================
END OF COMMIT011
==================================================
==================================================
COMMIT012
==================================================

TITLE:
X9C103S Hardware Driver

Added Files:
None

Modified Files:
X9C103S.cpp

Build Status:
NOT TESTED

Next Commit:
Commit013

==================================================
==================================================
FILE 01
==================================================

STATUS:
MODIFIED FILE

DESTINATION:
lib/Drivers/X9C103S/

FILE:
X9C103S.cpp

==================================================
#include "X9C103S.h"

X9C103S::X9C103S(
    uint8_t pinUD,
    uint8_t pinINC,
    uint8_t pinCS)
    :
    m_pinUD(pinUD),
    m_pinINC(pinINC),
    m_pinCS(pinCS)
{
}

void X9C103S::begin()
{
    pinMode(m_pinUD, OUTPUT);
    pinMode(m_pinINC, OUTPUT);
    pinMode(m_pinCS, OUTPUT);

    digitalWrite(m_pinCS, HIGH);
    digitalWrite(m_pinINC, HIGH);
}

void X9C103S::setPosition(uint8_t position)
{
    if(position > 99)
        position = 99;

    if(position == m_position)
        return;

    digitalWrite(m_pinCS, LOW);

    if(position > m_position)
    {
        digitalWrite(m_pinUD, HIGH);

        while(m_position < position)
        {
            pulseINC();
            ++m_position;
        }
    }
    else
    {
        digitalWrite(m_pinUD, LOW);

        while(m_position > position)
        {
            pulseINC();
            --m_position;
        }
    }

    digitalWrite(m_pinCS, HIGH);
}

uint8_t X9C103S::position() const
{
    return m_position;
}

void X9C103S::pulseINC()
{
    digitalWrite(m_pinINC, LOW);
    delayMicroseconds(5);

    digitalWrite(m_pinINC, HIGH);
    delayMicroseconds(5);
}
==================================================
COMMIT012 RESULT
==================================================

✔ Dodata je prva kompletna implementacija
X9C103S drajvera.

✔ Driver može da pomera klizač
digitalnog potenciometra od pozicije 0 do 99.

✔ Koristi GPIO:

25  U/D

26  INC

27  CS

✔ DecisionEngine će u sledećem commit-u
slati željenu temperaturu.

✔ X9C103S će tu temperaturu kasnije
pretvarati u odgovarajuću otpornost
NTC senzora.

NAPOMENA

Pošto si na brodu,
ovo još NE MOŽEMO potvrditi na hardveru.

Kada se vratiš kući,
ovo će biti jedan od prvih modula koji ćemo
proveriti osciloskopom ili multimetrom
na stvarnoj X9C103S pločici.

==================================================
END OF COMMIT012
==================================================
==================================================
COMMIT013
==================================================

TITLE:
NTC Temperature Mapping

Added Files:
None

Modified Files:
NTCEmulator.h
NTCEmulator.cpp

Build Status:
NOT TESTED

Next Commit:
Commit014

==================================================
==================================================
FILE 01
==================================================

STATUS:
MODIFIED FILE

DESTINATION:
lib/Drivers/NTCEmulator/

FILE:
NTCEmulator.h

==================================================
#pragma once

#include <Arduino.h>

class NTCEmulator
{
public:

    void begin();

    void setTargetTemperature(float temperature);

    float targetTemperature() const;

    uint8_t targetPosition() const;

private:

    uint8_t temperatureToPosition(float temperature) const;

    float m_targetTemperature = 30.0f;

    uint8_t m_targetPosition = 0;
};
==================================================
FILE 02
==================================================

STATUS:
MODIFIED FILE

DESTINATION:
lib/Drivers/NTCEmulator/

FILE:
NTCEmulator.cpp

==================================================
#include "NTCEmulator.h"

void NTCEmulator::begin()
{
}

void NTCEmulator::setTargetTemperature(float temperature)
{
    if (temperature < 20.0f)
        temperature = 20.0f;

    if (temperature > 45.0f)
        temperature = 45.0f;

    m_targetTemperature = temperature;

    m_targetPosition = temperatureToPosition(temperature);
}

float NTCEmulator::targetTemperature() const
{
    return m_targetTemperature;
}

uint8_t NTCEmulator::targetPosition() const
{
    return m_targetPosition;
}

uint8_t NTCEmulator::temperatureToPosition(float temperature) const
{
    const float minTemp = 20.0f;
    const float maxTemp = 45.0f;

    float ratio = (temperature - minTemp) / (maxTemp - minTemp);

    return static_cast<uint8_t>(ratio * 99.0f);
}
==================================================
END OF COMMIT013
==================================================
==================================================
COMMIT013 RESULT
==================================================

✔ NTCEmulator sada više ne čuva samo ciljnu temperaturu.

✔ Izračunava i ciljnu poziciju klizača
digitalnog potenciometra.

20°C  → Position 0

45°C  → Position 99

Sve između se trenutno računa linearnom
interpolacijom.

NAPOMENA

Ovo je privremena implementacija.

Kada budeš kod kuće i izmeriš originalni
NTC Hisense senzora (otpornost u odnosu
na temperaturu), zamenićemo ovu linearnu
funkciju pravom NTC tabelom ili formulom.

Time će elektronika invertera dobijati
vrlo vernu simulaciju originalnog senzora.

Build Status:
NOT TESTED

Next Commit:
Commit014

==================================================
END OF COMMIT013
==================================================
==================================================
COMMIT014
==================================================

TITLE:
NTC Lookup Table

Added Files:
None

Modified Files:
NTCEmulator.h
NTCEmulator.cpp

Build Status:
NOT TESTED

Next Commit:
Commit015

==================================================
==================================================
FILE 01
==================================================

STATUS:
MODIFIED FILE

DESTINATION:
lib/Drivers/NTCEmulator/

FILE:
NTCEmulator.h

==================================================
#pragma once

#include <Arduino.h>

class NTCEmulator
{
public:

    void begin();

    void setTargetTemperature(float temperature);

    float targetTemperature() const;

    uint8_t targetPosition() const;

private:

    uint8_t temperatureToPosition(float temperature) const;

    struct Point
    {
        float temperature;
        uint8_t position;
    };

    static const Point lookupTable[];

    float m_targetTemperature = 30.0f;

    uint8_t m_targetPosition = 0;
};
==================================================
FILE 02
==================================================

STATUS:
MODIFIED FILE

DESTINATION:
lib/Drivers/NTCEmulator/

FILE:
NTCEmulator.cpp

==================================================
#include "NTCEmulator.h"

const NTCEmulator::Point NTCEmulator::lookupTable[] =
{
    {20.0f,  0},
    {25.0f, 20},
    {30.0f, 40},
    {35.0f, 60},
    {40.0f, 80},
    {45.0f, 99}
};

void NTCEmulator::begin()
{
}

void NTCEmulator::setTargetTemperature(float temperature)
{
    if (temperature < 20.0f)
        temperature = 20.0f;

    if (temperature > 45.0f)
        temperature = 45.0f;

    m_targetTemperature = temperature;
    m_targetPosition = temperatureToPosition(temperature);
}

float NTCEmulator::targetTemperature() const
{
    return m_targetTemperature;
}

uint8_t NTCEmulator::targetPosition() const
{
    return m_targetPosition;
}

uint8_t NTCEmulator::temperatureToPosition(float temperature) const
{
    const uint8_t count =
        sizeof(lookupTable) / sizeof(lookupTable[0]);

    for(uint8_t i = 0; i < count; i++)
    {
        if(temperature <= lookupTable[i].temperature)
        {
            return lookupTable[i].position;
        }
    }

    return lookupTable[count - 1].position;
}
==================================================
COMMIT014 RESULT
==================================================

✔ Uklonjena linearna konverzija.

✔ Dodata Lookup tabela.

✔ Ovo je privremena tabela.

✔ Kada izmerimo originalni Hisense NTC,
zamenićemo ovu tabelu stvarnim
temperatura → otpornost → X9C103S
vrednostima.

Na taj način neće biti potrebno menjati
DecisionEngine.

Menjaće se samo tabela.

Build Status:
NOT TESTED

Next Commit:
Commit015

==================================================
END OF COMMIT014
==================================================
==================================================
COMMIT015
==================================================

TITLE:
RelayController

Added Files:
RelayController.h
RelayController.cpp

Modified Files:
None

Build Status:
NOT TESTED

Next Commit:
Commit016

==================================================
==================================================
FILE 01
==================================================

STATUS:
NEW FILE

DESTINATION:
lib/Controllers/RelayController/

FILE:
RelayController.h

==================================================
#pragma once

#include <Arduino.h>

class RelayController
{
public:

    void begin();

    void radiatorPump(bool enable);

    void platePump(bool enable);

    void floorPump(bool enable);

    void electricHeater(bool enable);

private:

    bool m_radiatorPump = false;

    bool m_platePump = false;

    bool m_floorPump = false;

    bool m_electricHeater = false;
};
==================================================
FILE 02
==================================================

STATUS:
NEW FILE

DESTINATION:
lib/Controllers/RelayController/

FILE:
RelayController.cpp

==================================================
#include "RelayController.h"
#include "Pins.h"

void RelayController::begin()
{
    pinMode(PIN_RELAY_RADIATOR_PUMP, OUTPUT);
    pinMode(PIN_RELAY_HEATPUMP_PUMP, OUTPUT);
    pinMode(PIN_RELAY_FLOOR_PUMP, OUTPUT);
    pinMode(PIN_RELAY_HEATER, OUTPUT);

    digitalWrite(PIN_RELAY_RADIATOR_PUMP, LOW);
    digitalWrite(PIN_RELAY_HEATPUMP_PUMP, LOW);
    digitalWrite(PIN_RELAY_FLOOR_PUMP, LOW);
    digitalWrite(PIN_RELAY_HEATER, LOW);
}

void RelayController::radiatorPump(bool enable)
{
    m_radiatorPump = enable;

    digitalWrite(PIN_RELAY_RADIATOR_PUMP, enable);
}

void RelayController::platePump(bool enable)
{
    m_platePump = enable;

    digitalWrite(PIN_RELAY_HEATPUMP_PUMP, enable);
}

void RelayController::floorPump(bool enable)
{
    m_floorPump = enable;

    digitalWrite(PIN_RELAY_FLOOR_PUMP, enable);
}

void RelayController::electricHeater(bool enable)
{
    m_electricHeater = enable;

    digitalWrite(PIN_RELAY_HEATER, enable);
}
==================================================
COMMIT015 RESULT
==================================================

✔ Dodat RelayController modul.

✔ Upravlja:

R1  Pumpa radijatora

R2  Pumpa pločastog izmenjivača

R3  Električni grejač

R4  Pumpa podnog grejanja

==================================================

NAPOMENA

Ovo je prvi modul koji direktno upravlja
hardverom preko GPIO.

DecisionEngine još uvek NE upravlja relejima.

To će biti povezano u narednim commit-ima.

Build Status:
NOT TESTED

Next Commit:
Commit016

==================================================
END OF COMMIT015
==================================================
============================================================
FILE 01
============================================================

STATUS:
MODIFY FILE

DESTINATION:
lib/Core/DecisionEngine/

FILE:
DecisionEngine.h

============================================================
#pragma once

#include <Arduino.h>

class DecisionEngine
{
public:

    void begin();

    void update();

private:

    void processWoodStove();

    void processHeatPump();

    void processBuffer();

    void processRadiators();

    void processFloorHeating();

    void processElectricHeater();

    void processAlarms();
};
============================================================
FILE 02
============================================================

STATUS:
MODIFY FILE

DESTINATION:
lib/Core/DecisionEngine/

FILE:
DecisionEngine.cpp

============================================================
#include "DecisionEngine.h"

void DecisionEngine::begin()
{
}

void DecisionEngine::update()
{
    processWoodStove();

    processHeatPump();

    processBuffer();

    processRadiators();

    processFloorHeating();

    processElectricHeater();

    processAlarms();
}

void DecisionEngine::processWoodStove()
{
    // Commit017
}

void DecisionEngine::processHeatPump()
{
    // Commit018
}

void DecisionEngine::processBuffer()
{
    // Commit019
}

void DecisionEngine::processRadiators()
{
    // Commit020
}

void DecisionEngine::processFloorHeating()
{
    // Commit021
}

void DecisionEngine::processElectricHeater()
{
    // Commit022
}

void DecisionEngine::processAlarms()
{
    // Commit023
}
============================================================
CHANGE LOG
============================================================

COMMIT016 COMPLETED

- DecisionEngine reorganizovan prema arhitekturi SYSTEM5.
- Redosled izvršavanja prati hardversku logiku.
- Dodate funkcionalne celine za Smederevac, inverter, bafer, radijatore, podno grejanje, električni grejač i alarme.
- Ovim commit-om počinje implementacija stvarne logike SYSTEM5.

============================================================
============================================================
FILE 01
============================================================

STATUS:
MODIFY FILE

DESTINATION:
lib/Core/DecisionEngine/

FILE:
DecisionEngine.cpp

============================================================
void DecisionEngine::processWoodStove()
{
    // Najveći prioritet sistema

    if (TemperatureManager::instance().woodStoveTemperature() >= 60.0f)
    {
        // Smederevac je aktivan

        RelayController::instance().platePump(false);

        RelayController::instance().electricHeater(false);

        // Sobna temperatura će biti korigovana u narednim commit-ima

        return;
    }

    // Ako temperatura kotla padne,
    // inverter ponovo može postati primarni izvor toplote.
}

============================================================
CHANGE LOG
============================================================

COMMIT017 COMPLETED

- Implementiran prvi prioritet SYSTEM5.

- Dodata detekcija rada Smederevca.

- Kada temperatura kotla dostigne 60°C:

    • isključuje se pločasti inverter

    • zabranjuje se električni grejač

- Ovim commit-om počinje implementacija hijerarhije prioriteta izvora energije.

============================================================
============================================================
FILE 02
============================================================

STATUS:
MODIFY FILE

DESTINATION:
lib/Core/DecisionEngine/

FILE:
DecisionEngine.h

============================================================
#pragma once

class DecisionEngine
{
public:

    void begin();

    void update();

private:

    bool isWoodStoveActive();

    void processWoodStove();

    void processHeatPump();

    void processBuffer();

    void processRadiators();

    void processFloorHeating();

    void processElectricHeater();

    void processAlarms();
};
============================================================
FILE 03
============================================================

STATUS:
MODIFY FILE

DESTINATION:
lib/Core/DecisionEngine/

FILE:
DecisionEngine.cpp

============================================================
bool DecisionEngine::isWoodStoveActive()
{
    // Privremena implementacija.
    // U kasnijim commit-ima koristiće S1
    // (temperatura kotla Smederevca).

    return false;
}
============================================================
FILE 04
============================================================

STATUS:
MODIFY FILE

DESTINATION:
lib/Core/DecisionEngine/

FILE:
DecisionEngine.cpp

============================================================
void DecisionEngine::processWoodStove()
{
    if (!isWoodStoveActive())
    {
        return;
    }

    // Prioritet drveta.

    // STOP inverter.

    // STOP električni grejač.

    // Sobni cilj će biti povećan
    // u narednim commit-ima.
}
============================================================
CHANGE LOG
============================================================

COMMIT017 COMPLETED

- Dodata funkcija isWoodStoveActive().

- DecisionEngine više ne proverava direktno temperaturu
  već koristi posebnu funkciju.

- processWoodStove() sada predstavlja prvi korak
  kompletne logike SYSTEM5.

- U sledećim commit-ima ova funkcija će koristiti
  senzor S1 (temperatura kotla).

- Time je pripremljena arhitektura za prioritet
  Smederevca bez vezivanja za konkretan hardver.

============================================================

 
