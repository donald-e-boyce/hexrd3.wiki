This is the top level instrument, assembled from the components: beam, oscillation_stage, and detectors.

#instrument module

## HEDMInstrument class
    def __init__(self, *, # keyword only args
                 beam=None,
                 detector_dict=None,
                 oscillation_stage=None,
                 eta_vector=None,
                 instrument_name=None,
                 tilt_calibration_mapping=None,
    ):
