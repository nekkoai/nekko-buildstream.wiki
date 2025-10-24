# ET-Powertop

* Source: `et-platform` repos: [et-top.cc](https://github.com/aifoundry-org/et-platform/blob/master/device-management-application/src/et-top.cc)

## Example

```
# docker run -it --device=/dev/et0_mgmt --rm ghcr.io/nekkoai/nekko-tools:latest /opt/nekko/platform/bin/et-powertop 0
et-powertop v1.21.0 device 0 14:54:23
Card ID: 288642659      ETSOC FW: v1.4.0        PMIC FW: v1.7.0
Contiguous Mem Alloc:   2057 MB   5083 MB/sec
Watts:
        CARD        avg: 26.77  min: 16.89  max: 45.94
        - ETSOC     avg: 16.91  min:  9.32  max: 35.58
          - MINION  avg:  8.04  min:  3.39  max: 19.16
          - SRAM    avg:  1.89  min:  0.37  max:  7.64
          - NOC     avg:  3.23  min:  1.82  max:  5.03
          - OTHER   avg:  3.75  min:  3.75  max:  3.75
Temp(C):
        ETSOC       avg: 0      min: 0      max: 0
        - MINION    avg: 39     min: 35     max: 43
Compute:
        Utilization Minion   (%)  avg: 47     min: 1      max: 100
                    DMA Read (%)  avg: 47     min: 1      max: 100
                    DMA Write(%)  avg: 1      min: 1      max: 100
        Throughput  Kernel/sec    avg: 12     min: 8      max: 15
        DDR BW      Read  (MB/s)  avg: 26810  min: 12     max: 99843
                    Write (MB/s)  avg: 2655   min: 1      max: 9313
        SC BW       Read  (MB/s)  avg: 0      min: 1      max: 1015640
                    Write (MB/s)  avg: 0      min: 1      max: 290839
        PCI DMA BW  Read  (MB/s)  avg: 11727  min: 4471   max: 15934
                    Write (MB/s)  avg: 12569  min: 75     max: 15979
Queues:
        SQ0: msgs: 31188      msgs/sec: 283527     util%: 98
        SQ1: msgs: 25         msgs/sec: 89814      util%: 0
        CQ0: msgs: 31178      msgs/sec: 73540      util%: 0
```

# dev_mngt_service

* Source: `et-platform` [dev_mngt_service.cc](https://github.com/aifoundry-org/et-platform/blob/master/device-management-application/src/dev_mngt_service.cc)

## Example

### ASIC revision

```
$ docker run -it --device=/dev/et0_mgmt --rm ghcr.io/nekkoai/nekko-tools:latest /opt/nekko/platform/bin/dev_mngt_service -m DM_CMD_GET_ASIC_CHIP_REVISION 0
2025/08/20 15:36:38 617510      VERBOSE_LOW [dev_mngt_service.cc->validCommand:1503]    ET [DEV_MNGT_SERVICE][TH:139975514109824]: command: DM_CMD_GET_ASIC_CHIP_REVISION code 3

2025/08/20 15:36:38 628652      INFO [dev_mngt_service.cc->runService:469]      ET [DEV_MNGT_SERVICE][TH:139975514109824]: Host Latency: 0 ms

2025/08/20 15:36:38 628655      INFO [dev_mngt_service.cc->runService:470]      ET [DEV_MNGT_SERVICE][TH:139975514109824]: Device Latency: 9 us

2025/08/20 15:36:38 628655      INFO [dev_mngt_service.cc->runService:471]      ET [DEV_MNGT_SERVICE][TH:139975514109824]: Service request succeeded

2025/08/20 15:36:38 628657      INFO [dev_mngt_service.cc->verifyService:621]   ET [DEV_MNGT_SERVICE][TH:139975514109824]: ASIC Revision: 597
```

### Module serial number

```
# docker run -it --device=/dev/et0_mgmt --rm ghcr.io/nekkoai/nekko-tools:latest /opt/nekko/platform/bin/dev_mngt_service -m DM_CMD_GET_MODULE_SERIAL_NUMBER 0
2025/08/20 15:50:17 877554      VERBOSE_LOW [dev_mngt_service.cc->validCommand:1503]    ET [DEV_MNGT_SERVICE][TH:140492193367936]: command: DM_CMD_GET_MODULE_SERIAL_NUMBER code 2
...
2025/08/20 15:50:17 888296      INFO [dev_mngt_service.cc->verifyService:545]   ET [DEV_MNGT_SERVICE][TH:140492193367936]: Lot ID       = T6M181 0x0000000746581201
2025/08/20 15:50:17 888298      INFO [dev_mngt_service.cc->verifyService:546]   ET [DEV_MNGT_SERVICE][TH:140492193367936]: Wafer ID     = 0x01 (1)
2025/08/20 15:50:17 888299      INFO [dev_mngt_service.cc->verifyService:547]   ET [DEV_MNGT_SERVICE][TH:140492193367936]: X Coordinate = 0x07 (7)
2025/08/20 15:50:17 888300      INFO [dev_mngt_service.cc->verifyService:548]   ET [DEV_MNGT_SERVICE][TH:140492193367936]: Y Coordinate = 0x04 (4)
```

## Help Output

```
$ docker run -it --device=/dev/et0_mgmt --rm ghcr.io/nekkoai/nekko-tools:latest /opt/nekko/platform/bin/dev_mngt_service --help 
Usage: dev_mngt_service -o ncode | -m command [-n node] [-u nmsecs] [-h][-c ncount | -p npower | -r nreset | -s nspeed | -w nwidth | -l nlevel | -e nswtemp | -i npath | -f minionfreq,nocfreq | -g get_slot_name | -t tracebuf | -v module,voltage | -d partid | -V | -z <L2 SCP size>, <L2 size>, <L3 size> | <fru_binary_file> | <vmin_lut_binary_file> 

	-o, --code=ncode
		Command by ID (see below)

		Ex. dev_mngt_service -o 0

	-m, --command=command
		Command by name:

			3: DM_CMD_GET_ASIC_CHIP_REVISION
			53: DM_CMD_GET_ASIC_FREQUENCIES
			59: DM_CMD_GET_ASIC_LATENCY
			56: DM_CMD_GET_ASIC_PER_CORE_DATAPATH_UTILIZATION
			58: DM_CMD_GET_ASIC_STALLS
			57: DM_CMD_GET_ASIC_UTILIZATION
			32: DM_CMD_GET_ASIC_VOLTAGE
			65: DM_CMD_GET_DEVICE_ERROR_EVENTS
			54: DM_CMD_GET_DRAM_BANDWIDTH
			55: DM_CMD_GET_DRAM_CAPACITY_UTILIZATION
			16: DM_CMD_GET_FIRMWARE_BOOT_STATUS
			71: DM_CMD_GET_FRU
			13: DM_CMD_GET_FUSED_PUBLIC_KEYS
			40: DM_CMD_GET_MAX_MEMORY_ERROR
			63: DM_CMD_GET_MM_ERROR_COUNT
			61: DM_CMD_GET_MM_STATS
			27: DM_CMD_GET_MODULE_CURRENT_TEMPERATURE
			46: DM_CMD_GET_MODULE_DDR_BW_COUNTER
			47: DM_CMD_GET_MODULE_DDR_ECC_UECC
			14: DM_CMD_GET_MODULE_FIRMWARE_REVISIONS
			9: DM_CMD_GET_MODULE_FORM_FACTOR
			0: DM_CMD_GET_MODULE_MANUFACTURE_NAME
			39: DM_CMD_GET_MODULE_MAX_DDR_BW
			38: DM_CMD_GET_MODULE_MAX_TEMPERATURE
			7: DM_CMD_GET_MODULE_MEMORY_SIZE_MB
			11: DM_CMD_GET_MODULE_MEMORY_TYPE
			10: DM_CMD_GET_MODULE_MEMORY_VENDOR_PART_NUMBER
			1: DM_CMD_GET_MODULE_PART_NUMBER
			5: DM_CMD_GET_MODULE_PCIE_ADDR
			45: DM_CMD_GET_MODULE_PCIE_ECC_UECC
			6: DM_CMD_GET_MODULE_PCIE_NUM_PORTS_MAX_SPEED
			33: DM_CMD_GET_MODULE_POWER
			23: DM_CMD_GET_MODULE_POWER_STATE
			34: DM_CMD_GET_MODULE_RESIDENCY_POWER_STATES
			29: DM_CMD_GET_MODULE_RESIDENCY_THROTTLE_STATES
			8: DM_CMD_GET_MODULE_REVISION
			2: DM_CMD_GET_MODULE_SERIAL_NUMBER
			48: DM_CMD_GET_MODULE_SRAM_ECC_UECC
			25: DM_CMD_GET_MODULE_STATIC_TDP_LEVEL
			21: DM_CMD_GET_MODULE_TEMPERATURE_THRESHOLDS
			30: DM_CMD_GET_MODULE_UPTIME
			31: DM_CMD_GET_MODULE_VOLTAGE
			69: DM_CMD_GET_SHIRE_CACHE_CONFIG
			60: DM_CMD_GET_SP_STATS
			73: DM_CMD_GET_VMIN_LUT
			137: DM_CMD_MDI_DISABLE_SINGLE_STEP
			139: DM_CMD_MDI_DUMP_GPR
			136: DM_CMD_MDI_ENABLE_SINGLE_STEP
			133: DM_CMD_MDI_GET_HART_STATUS
			131: DM_CMD_MDI_HALT_HART
			141: DM_CMD_MDI_READ_CSR
			138: DM_CMD_MDI_READ_GPR
			143: DM_CMD_MDI_READ_MEM
			130: DM_CMD_MDI_RESET_HART
			132: DM_CMD_MDI_RESUME_HART
			128: DM_CMD_MDI_SELECT_HART
			134: DM_CMD_MDI_SET_BREAKPOINT
			129: DM_CMD_MDI_UNSELECT_HART
			135: DM_CMD_MDI_UNSET_BREAKPOINT
			142: DM_CMD_MDI_WRITE_CSR
			140: DM_CMD_MDI_WRITE_GPR
			144: DM_CMD_MDI_WRITE_MEM
			64: DM_CMD_MM_RESET
			52: DM_CMD_RESET_ETSOC
			41: DM_CMD_SET_DDR_ECC_COUNT
			15: DM_CMD_SET_FIRMWARE_UPDATE
			20: DM_CMD_SET_FIRMWARE_VALID
			19: DM_CMD_SET_FIRMWARE_VERSION_COUNTER
			37: DM_CMD_SET_FREQUENCY
			70: DM_CMD_SET_FRU
			24: DM_CMD_SET_MODULE_ACTIVE_POWER_MANAGEMENT
			12: DM_CMD_SET_MODULE_PART_NUMBER
			26: DM_CMD_SET_MODULE_STATIC_TDP_LEVEL
			22: DM_CMD_SET_MODULE_TEMPERATURE_THRESHOLDS
			35: DM_CMD_SET_MODULE_VOLTAGE
			42: DM_CMD_SET_PCIE_ECC_COUNT
			50: DM_CMD_SET_PCIE_LANE_WIDTH
			49: DM_CMD_SET_PCIE_MAX_LINK_SPEED
			44: DM_CMD_SET_PCIE_RESET
			51: DM_CMD_SET_PCIE_RETRAIN_PHY
			68: DM_CMD_SET_SHIRE_CACHE_CONFIG
			17: DM_CMD_SET_SP_BOOT_ROOT_CERT
			43: DM_CMD_SET_SRAM_ECC_COUNT
			62: DM_CMD_SET_STATS_RUN_CONTROL
			18: DM_CMD_SET_SW_BOOT_ROOT_CERT
			36: DM_CMD_SET_THROTTLE_POWER_STATE_TEST
			72: DM_CMD_SET_VMIN_LUT

		Ex. dev_mngt_service -m DM_CMD_GET_MODULE_MANUFACTURE_NAME

	-n, --node=node
		Device node by index

		Ex. dev_mngt_service -o 0 -n 0

	-u, --timeout=nmsecs
		timeout in miliseconds

		Ex. dev_mngt_service -o 0 -u 70000

	-h, --help
		Print usage; this output

		Ex. dev_mngt_service -h

	-c, --memcount=ncount
		Set memory ECC count for DDR, SRAM, or PCIE (ex. 0)

		Ex. dev_mngt_service -o 41 -c 0
		Ex. dev_mngt_service -m DM_CMD_SET_DDR_ECC_COUNT -c 0

		Ex. dev_mngt_service -o 42 -c 0
		Ex. dev_mngt_service -m DM_CMD_SET_PCIE_ECC_COUNT -c 0

		Ex. dev_mngt_service -o 43 -c 0
		Ex. dev_mngt_service -m DM_CMD_SET_SRAM_ECC_COUNT -c 0

	-p, --active_pwr_mgmt=active_pwr_m
		Set active power management:

			2: ACTIVE_POWER_MANAGEMENT_INVALID
			1: ACTIVE_POWER_MANAGEMENT_TURN_ON
			0: ACTIVE_POWER_MANAGEMENT_TURN_OFF

		Ex. dev_mngt_service -o 24 -p 0
		Ex. dev_mngt_service -m SET_MODULE_ACTIVE_POWER_MANAGEMENT -p 0

	-r, --pciereset=nreset
		Set reset type:

			2: PCIE_RESET_WARM
			1: PCIE_RESET_HOT
			0: PCIE_RESET_FLR

		Ex. dev_mngt_service -o 44 -r 0
		Ex. dev_mngt_service -m DM_CMD_SET_PCIE_RESET -r 0

	-s, --pciespeed=nspeed
		Set PCIE link speed:

			1: PCIE_LINK_SPEED_GEN4
			0: PCIE_LINK_SPEED_GEN3

		Ex. dev_mngt_service -o 49 -s 0
		Ex. dev_mngt_service -m DM_CMD_SET_PCIE_MAX_LINK_SPEED -s 0

	-w, --pciewidth=nwidth
		Set PCIE lane width:

			1: PCIE_LANE_W_SPLIT_x8
			0: PCIE_LANE_W_SPLIT_x4

		Ex. dev_mngt_service -o 50 -w 0
		Ex. dev_mngt_service -m DM_CMD_SET_PCIE_LANE_WIDTH -w 0

	-l, --tdplevel=nlevel
		Set TDP level:


		Ex. dev_mngt_service -o 26 -l 0
		Ex. dev_mngt_service -m DM_CMD_SET_MODULE_STATIC_TDP_LEVEL -l 0

	-e, --thresholds=nswtemp
		Set temperature thresholds (sw)

		Ex. dev_mngt_service -o 22 -e 80
		Ex. dev_mngt_service -m DM_CMD_SET_MODULE_TEMPERATURE_THRESHOLDS -e 80

	-i, --imagepath=npath
		Set Firmware Update

		Ex. dev_mngt_service -o 15 -i path-to-flash-image
		Ex. dev_mngt_service -m DM_CMD_SET_FIRMWARE_UPDATE -i path-to-flash-image

	-t, --trace=[SP|MM|CM|SPST|MMST]:[disable|enable|extract|reset|to_memory|to_uart],...
		Perform Trace Operations {disable, enable, extract, reset, to_memory, to_uart} for Trace Type {SP, MM, CM, SPST, MMST}

		Ex. dev_mngt_service -t SP:enable,extract,reset,to_memory

	-f, --frequencies=minionfreq,nocfreq
		Set Frequency (MHz)

		Ex. dev_mngt_service -o 37 -f 400,200
		Ex. dev_mngt_service -m DM_CMD_SET_FREQUENCY -f 400,200

	-V, --version
		Print DM Application version

		Ex. dev_mngt_service -V

	-v, --voltage=module,voltage
		Set Voltage (mV)

		Ex. dev_mngt_service -o 35 -v DDR,715
		Ex. dev_mngt_service -m DM_CMD_SET_MODULE_VOLTAGE -v DDR,715

	-d, --partid=partID
		Set Part ID

		Ex. dev_mngt_service -o 12 -d 320
		Ex. dev_mngt_service -m DM_CMD_SET_MODULE_PART_NUMBER -d 320

	-z <L2 SCP size>, <L2 size>, <L3 size>  in (MB)
		Set shire cache configuration

		Ex. dev_mngt_service -o 68 -z 80,16,32 (Default Cache partition values in MB)
		Ex. dev_mngt_service -m DM_CMD_SET_SHIRE_CACHE_CONFIG -z 80,16,32 (Default Cache partition values in MB)

	<FRU binary file>
		Update PMIC NVM with FRU data in accompanying file

		Ex. dev_mngt_service -o 70 fru.bin (Binary file containing FRU data)
		Ex. dev_mngt_service -m DM_CMD_SET_FRU fru.bin (Binary file containing FRU data)

	<VMIN LUT binary file>
		Save Vmin LUT frequency (in MHz) and voltage (in mV) pairs for MINION, L2CACHE, NOC, PCIE_LOGIC, DDR, MAXION to persistent memory
		Ex. dev_mngt_service -o 72 vminLut.bin (Binary file containing frequency[MHz]/voltage[encoded] pairs)
		Ex. dev_mngt_service -m DM_CMD_SET_VMIN_LUT vminLut.bin (Binary file containing frequency[MHz]/voltage[encoded] pairs)
```