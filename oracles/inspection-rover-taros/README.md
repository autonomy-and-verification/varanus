# README

This contains versions of the Inspection Rover case study model that we used for the "Varanus: Runtime Verification for CSP" paper at TAROS 2025. The extended version of this paper, in the Journal of Robotics and Autonomous Systems, uses the same example but a slightly different model (see the `inspection-rover-ras` directory).

To re-run the offline checks on our model you can run `python2 varanus-python/varanus.py offline inspection-rover-test/config_rover5_full_log_correct.yaml` for the correct trace, and `python2 varanus-python/varanus.py offline inspection-rover-test/config_rover5_full_log_faulty.yaml` for a faulty trace.

* ROVER_SYSTEM is wrong, it can't do rad_level.green first (which is the first event in the log)
* ROVER_SYSTEM2 seems ok, barring the alphabet mismatch



