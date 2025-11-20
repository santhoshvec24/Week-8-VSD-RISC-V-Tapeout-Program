# Week-8-VSD-RISC-V-Tapeout-Program

sta_across_pvt_route.tcl
```bash
set list_of_lib_files(1)  "sky130_fd_sc_hd__tt_025C_1v80.lib"
set list_of_lib_files(2)  "sky130_fd_sc_hd__tt_100C_1v80.lib"
set list_of_lib_files(3)  "sky130_fd_sc_hd__ff_100C_1v65.lib"
set list_of_lib_files(4)  "sky130_fd_sc_hd__ff_100C_1v95.lib"
set list_of_lib_files(5)  "sky130_fd_sc_hd__ff_n40C_1v56.lib"
set list_of_lib_files(6)  "sky130_fd_sc_hd__ff_n40C_1v65.lib"
set list_of_lib_files(7)  "sky130_fd_sc_hd__ff_n40C_1v76.lib"
set list_of_lib_files(8)  "sky130_fd_sc_hd__ff_n40C_1v95.lib"
set list_of_lib_files(9)  "sky130_fd_sc_hd__ss_100C_1v40.lib"
set list_of_lib_files(10) "sky130_fd_sc_hd__ss_100C_1v60.lib"
set list_of_lib_files(11) "sky130_fd_sc_hd__ss_n40C_1v28.lib"
set list_of_lib_files(12) "sky130_fd_sc_hd__ss_n40C_1v35.lib"
set list_of_lib_files(13) "sky130_fd_sc_hd__ss_n40C_1v40.lib"
set list_of_lib_files(14) "sky130_fd_sc_hd__ss_n40C_1v44.lib"
set list_of_lib_files(15) "sky130_fd_sc_hd__ss_n40C_1v60.lib"
set list_of_lib_files(16) "sky130_fd_sc_hd__ss_n40C_1v76.lib"


set run_tag $::env(RUN_TAG)

set_cmd_units -time ns -capacitance pF -current mA -voltage V -resistance kOhm -distance um
set_units -time ns -capacitance pF -current mA -voltage V -resistance kOhm -distance um

read_db /openlane/designs/riscv_core/runs/$run_tag/results/routing/riscv_core.odb
read_spef /openlane/designs/riscv_core/runs/$run_tag/results/final/spef/multicorner/riscv_core.nom.spef
current_design

puts "###############################"
puts "### START of Post-Route STA ###"
puts "###############################"
for {set i 1} {$i <= [array size list_of_lib_files]} {incr i} {
puts "Running Corner $i: $list_of_lib_files($i)"
read_liberty $::env(PDK_ROOT)/sky130A/libs.ref/sky130_fd_sc_hd/lib/$list_of_lib_files($i)

read_sdc /openlane/designs/riscv_core/src/riscv_base_post_cts.sdc

check_setup -verbose

if { $i == 1 } {
    exec echo -n > /openlane/designs/riscv_core/sta_output_$run_tag/route/corners_list.txt
    exec echo -n > /openlane/designs/riscv_core/sta_output_$run_tag/route/sta_worst_max_slack.txt
    exec echo -n > /openlane/designs/riscv_core/sta_output_$run_tag/route/sta_worst_min_slack.txt
    exec echo -n > /openlane/designs/riscv_core/sta_output_$run_tag/route/sta_tns.txt
    exec echo -n > /openlane/designs/riscv_core/sta_output_$run_tag/route/sta_wns.txt
    
} else {
    # Do nothing
}

exec echo "$list_of_lib_files($i)" >> /openlane/designs/riscv_core/sta_output_$run_tag/route/corners_list.txt

report_checks -path_delay min_max -fields {nets cap slew input_pins fanout} -digits {4} > /openlane/designs/riscv_core/sta_output_$run_tag/route/sta_min_max_$list_of_lib_files($i).txt

exec echo -ne "$list_of_lib_files($i)    " >> /openlane/designs/riscv_core/sta_output_$run_tag/route/sta_worst_max_slack.txt
report_worst_slack -max -digits {4} >> /openlane/designs/riscv_core/sta_output_$run_tag/route/sta_worst_max_slack.txt

exec echo -ne "$list_of_lib_files($i)    " >> /openlane/designs/riscv_core/sta_output_$run_tag/route/sta_worst_min_slack.txt
report_worst_slack -min -digits {4} >> /openlane/designs/riscv_core/sta_output_$run_tag/route/sta_worst_min_slack.txt

exec echo -ne "$list_of_lib_files($i)    " >> /openlane/designs/riscv_core/sta_output_$run_tag/route/sta_tns.txt
report_tns -digits {4} >> /openlane/designs/riscv_core/sta_output_$run_tag/route/sta_tns.txt

exec echo -ne "$list_of_lib_files($i)    " >> /openlane/designs/riscv_core/sta_output_$run_tag/route/sta_wns.txt
report_wns -digits {4} >> /openlane/designs/riscv_core/sta_output_$run_tag/route/sta_wns.txt
}
puts "#############################"
puts "### END of Post-Route STA ###"
puts "#############################"

exit
```

Use the provided TCL script to run STA across multiple corners (TT, SS, FF, etc.). 

Use report_checks with appropriate switches (-path_delay, -fields, -nosplit, etc.) to 
display SPEF annotation. 

Capture key metrics for each corner: 

o Worst Negative Slack (WNS) 

o Total Negative Slack (TNS) 

o Worst Hold Slack (WHS) 

o Total Hold Slack (THS) 


Compare with Post-Synthesis Results (Week 3) 





NOTE: Writing powered verilog netlist

```
write_powered_verilog -output_def riscv_core_powered_verilog.def -output_nl $::env(routing_logs)/$::env(DESIGN_NAME).nl.v -output_pnl $::env(routing_logs)/$::env(DESIGN_NAME).powered.v
set_netlist $::env(routing_logs)/$::env(DESIGN_NAME).powered.v
```












## Summary:

By the end of Week 8, you will: 

- Perform Post-Layout STA with SPEF annotation across PVT corners. 

- Visualize how parasitic effects alter timing characteristics.
  
- Gain a complete end-to-end understanding of the SoC physical design and timing closure process — the final step before tape-out.

  
