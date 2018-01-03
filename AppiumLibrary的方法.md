ELE Input Code
    [Arguments]    ${num}
    ${len}    Get Length    ${num}
    : FOR    ${i}    IN RANGE    ${len}
    \    ${j}    Evaluate    int(str(${num})[${i}])+7
    \    Press Keycode    ${j}