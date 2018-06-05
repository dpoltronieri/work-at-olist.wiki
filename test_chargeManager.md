The tests were made using the **unittest** framework and tested:

* test_same_day_reduced_call: a call starting and ending inside the reducedTariff on the same day
* test_same_day_normal_call: a call starting and ending outside the reducedTariff on the same day
* test_same_day_normal_half_reduced_call: a call starting inside the reducedTariff and ending outside the reducedTariff on the same day
* test_same_day_reduced_half_normal_call: a call starting outside the reducedTariff and ending inside the reducedTariff on the same day
* test_next_day_over_reducedTariffTime_call: a call starting before th reducedTariff period on one day, and endin after the reducedTariff period on the next day
* test_next_day_under_reducedTariffTime_call: a call starting after th reducedTariff period on one day, and endin before the reducedTariff period on the next day
* test_incorrect_call_order: a call that receives the call ending before it had started
