`timescale 1ns/1ps

module tb_digital_controller;

    logic reset;
    logic enable;
    logic input_a;
    logic input_b;
    logic output_y;

    integer pass_count = 0;
    integer fail_count = 0;

    // DUT INSTANTIATION
    digital_controller dut (
        .reset(reset),
        .enable(enable),
        .input_a(input_a),
        .input_b(input_b),
        .output_y(output_y)
    );

    // WAVEFORM GENERATION
    initial begin
        $dumpfile("dump.vcd");
        $dumpvars(0, tb_digital_controller);
    end

    // CHECK TASK
    task automatic check_case(
        input string name,
        input logic r, e, a, b,
        input logic expected
    );
    begin
        reset   = r;
        enable  = e;
        input_a = a;
        input_b = b;

        #10;

        if (output_y === expected) begin
            $display("PASS %s Expected=%b Observed=%b",
                     name, expected, output_y);
            pass_count++;
        end
        else begin
            $display("FAIL %s Expected=%b Observed=%b",
                     name, expected, output_y);
            fail_count++;
        end
    end
    endtask

    // TEST CASES
    initial begin

        $display("DIGITAL CONTROLLER TESTBENCH");

        // Normal test cases
        check_case("T01",0,0,0,0,0);
        check_case("T02",0,0,0,1,0);
        check_case("T03",0,0,1,0,0);
        check_case("T04",0,0,1,1,0);

        check_case("T05",0,1,0,0,0);
        check_case("T06",0,1,0,1,0);
        check_case("T07",0,1,1,0,0);
        check_case("T08",0,1,1,1,1);

        // Reset test cases
        check_case("T09",1,0,0,0,0);
        check_case("T10",1,0,0,1,0);
        check_case("T11",1,0,1,0,0);
        check_case("T12",1,0,1,1,0);

        check_case("T13",1,1,0,0,0);
        check_case("T14",1,1,0,1,0);
        check_case("T15",1,1,1,0,0);
        check_case("T16",1,1,1,1,0);

        // Missing input
        check_case("MISSING_INPUT",
                   0,1,1'bx,1,1'bx);

        // Invalid reset
        check_case("INVALID_RESET",
                   1'bx,1,1,1,1'bx);

        // Summary
        $display("-----------------------------");
        $display("PASS COUNT = %0d",pass_count);
        $display("FAIL COUNT = %0d",fail_count);
        $display("TOTAL = %0d",pass_count+fail_count);

        if (fail_count == 0)
            $display("ALL TESTS PASSED");
        else
            $display("SOME TESTS FAILED");

        $display("-----------------------------");

        #10;
        $finish;

    end

endmodule
