verilate(alu_test SOURCES alu.v TRACE_VCD)
verilate(regfile_test SOURCES regfile.v TRACE_VCD)
verilate(imem_test SOURCES imem.v TRACE_VCD VERILATOR_ARGS --vpi)
verilate(decode_test SOURCES decode.v TRACE_VCD VERILATOR_ARGS -Wno-fatal)
