![AOSP](https://img.shields.io/badge/AOSP-14%20(r67)-3DDC84?logo=android&logoColor=white)
![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-4-C51A4A?logo=raspberrypi&logoColor=white)
![Raspberry Vanilla](https://img.shields.io/badge/Raspberry-Vanilla-7C3AED?logo=raspberrypi&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-22.04-E95420?logo=ubuntu&logoColor=white)
![Git](https://img.shields.io/badge/Git-repo-F05032?logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-projeto-181717?logo=github&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-scripts-4EAA25?logo=gnubash&logoColor=white)
![Build](https://img.shields.io/badge/Build-Soong%20%2F%20Make-2F6FED?logo=gnu&logoColor=white)
![ccache](https://img.shields.io/badge/ccache-build%20r%C3%A1pido-D97706)
![ADB](https://img.shields.io/badge/ADB-depura%C3%A7%C3%A3o-0F9D8F?logo=android&logoColor=white)
![Controle](https://img.shields.io/badge/Controle-USB%20%2F%20GPIO-1E9E5A)
![Status](https://img.shields.io/badge/Status-em%20desenvolvimento-2563EB)
![Fliperama](https://img.shields.io/badge/Fliperama-arcade-FF1E6E)

---


## !/system/bin/sh
# Teste de carga térmica da Raspberry Pi 4B (issue #14 / BN-07A).

 Uso (no Android):  sh thermal_stress.sh [minutos] [intervalo_em_segundos]

 Padrão: 30 minutos, uma amostra a cada 10 s.

 O script carrega todos os núcleos da CPU com laços ocupados e grava um CSV em

 /data/local/tmp. A carga de GPU não é gerada aqui: rode ao mesmo tempo o

 emulador com um jogo exigente (ou um benchmark de GPU).

 Rode com o gabinete FECHADO, na configuração final de ventilação.

MIN=${1:-30}

INT=${2:-10}

STAMP=$(date +%Y%m%d_%H%M%S)

OUT=/data/local/tmp/thermal_${STAMP}.csv

PIDS=/data/local/tmp/thermal_pids_${STAMP}

TEMP=/sys/class/thermal/thermal_zone0/temp

FREQ=/sys/devices/system/cpu/cpu0/cpufreq/scaling_cur_freq

NCPU=$(grep -c '^processor' /proc/cpuinfo)

TOTAL=$((MIN * 60))

if [ ! -r "$TEMP" ]; then
   
     echo "Não consegui ler $TEMP"
    
     exit 1

fi

HAVE_VC=0

 command -v vcgencmd >/dev/null 2>&1 && HAVE_VC=1

 cleanup() {
 
   if [ -f "$PIDS" ]; then

        kill $(cat "$PIDS") 2>/dev/null

        rm -f "$PIDS"

    fi

}

trap cleanup EXIT INT TERM


echo "segundos,temp_c,freq_khz,throttled" > "$OUT"

echo "Gravando em $OUT (${MIN} min, a cada ${INT} s, ${NCPU} núcleos)"

# carga de CPU: um laço ocupado por núcleo

i=0

while [ "$i" -lt "$NCPU" ]; do

    ( while :; do :; done ) &

    echo $! >> "$PIDS"

    i=$((i + 1))

done

START=$(date +%s)

MAXT=0

MINF=99999999

while :; do

    NOW=$(date +%s)

    EL=$((NOW - START))

    [ "$EL" -gt "$TOTAL" ] && break

    T=$(cat "$TEMP")

    F=$(cat "$FREQ" 2>/dev/null)

    [ -z "$F" ] && F=0

    TC="$((T / 1000)).$(( (T % 1000) / 100 ))"

    TH="n/a"

    [ "$HAVE_VC" -eq 1 ] && TH=$(vcgencmd get_throttled 2>/dev/null | cut -d= -f2)

    echo "${EL},${TC},${F},${TH}" >> "$OUT"

    [ "$T" -gt "$MAXT" ] && MAXT=$T

    [ "$F" -gt 0 ] && [ "$F" -lt "$MINF" ] && MINF=$F

    sleep "$INT"

done

cleanup

UV=$(dmesg 2>/dev/null | grep -ciE "under-?volt")

echo "----- Resumo -----"

echo "Temperatura máxima: $((MAXT / 1000)).$(( (MAXT % 1000) / 100 )) °C (limite do critério: 75 °C)"

echo "Frequência mínima:  ${MINF} kHz"

echo "Registros de under-voltage no dmesg: ${UV}"

echo "CSV: $OUT"