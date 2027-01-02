# SPDX-FileCopyrightText: 2027 The P4 Language Consortium
#
# SPDX-License-Identifier: Apache-2.0

set(abs_top_srcdir "${PROJECT_SOURCE_DIR}")
set(abs_top_builddir "${PROJECT_BINARY_DIR}")
configure_file(
  "${CMAKE_CURRENT_SOURCE_DIR}/run_one_test.py.in"
  "${CMAKE_CURRENT_BINARY_DIR}/run_one_test.py"
  @ONLY
)

function(add_simple_switch_cli_test TEST_NAME JSON_FILE)
  add_test(
    NAME "simple_switch/CLI_tests/${TEST_NAME}"
    COMMAND "${Python3_EXECUTABLE}"
      "${CMAKE_CURRENT_BINARY_DIR}/run_one_test.py"
      --simple-switch "$<TARGET_FILE:simple_switch>"
      --thrift-py-dir "${THRIFT_SRC_GEN_PY_DIR}"
      "${CMAKE_CURRENT_SOURCE_DIR}/testdata"
      "${TEST_NAME}"
      "${JSON_FILE}"
      ${ARGN}
  )
  set_tests_properties("simple_switch/CLI_tests/${TEST_NAME}" PROPERTIES TIMEOUT 120)
endfunction()

add_simple_switch_cli_test(table_dump_old ecmp.json)
add_simple_switch_cli_test(table_dump ecmp.json)
add_simple_switch_cli_test(table_dump_extra table_dump_extra.json)
add_simple_switch_cli_test(indirect_res indirect_res.json)
add_simple_switch_cli_test(mc_dump ecmp.json --pre SimplePreLAG)
add_simple_switch_cli_test(pvs pvs.json)
add_simple_switch_cli_test(table_modify ecmp.json)
add_simple_switch_cli_test(set_toeplitz_hash_key ecmp.json)
add_simple_switch_cli_test(bad_values ecmp.json)
