verilate(alu_test SOURCES alu.sv TRACE_VCD)
verilate(regfile_test SOURCES regfile.sv TRACE_VCD)
verilate(imem_test SOURCES imem.sv TRACE_VCD VERILATOR_ARGS --vpi)
verilate(decode_test SOURCES decode.sv TRACE_VCD VERILATOR_ARGS -Wno-fatal)
