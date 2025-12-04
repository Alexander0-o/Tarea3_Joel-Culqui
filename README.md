#!/bin/bash

# Archivo donde se guaradran los datos
archivo="monitoreo_recursos.txt"

# Encabezado de columnas
echo "Tiempo(s) | CPU_libre(%) | Memoria_libre(%) | Disco_libre(%)" > $archivo

# Tiempo total: 5 minutos = 300 segundos
# Intervalo: 60 segundos
for t in 60 120 180 240 300
do
    # ------------------------
    # 1. CPU libre total
    # ------------------------
    # Obtengo todas las lineas %CpuX del comando top
     cpu_libre=$(top -bn1 | grep "%Cpu" | awk -F',' '{print $4}' | awk '{sum+=$1} END {print sum/NR}')
    # El 4to campo (id) es %CPU idle -> lo sumamos y promedio entre nucleos.

    # ------------------------
    # 2. Memoria libre (%)
    # ------------------------
    mem_libre=$(free -h | grep "Mem:" | awk '{printf("%.2f", ($7/$2)*100)}')
    # Usamos "available" (columna 7) para calcular memoria realmente libre.

    # ------------------------
    # 3. Disco libre (%)
    # ------------------------
    disco_libre=$(df -h / | grep "/" | awk '{gsub("%","",$5); print 100-$5}')
    # Columna 5 del df es el porcentaje usado ---->  libre = 100 -  usado.

    # ------------------------
    # Guardar en el archivo
    # ------------------------
    echo "$t | $cpu_libre | $mem_libre | $disco_libre" >> $archivo

    sleep 60
done
