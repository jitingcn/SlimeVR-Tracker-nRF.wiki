```mermaid
flowchart TD
    Start(["Start Calibration Request"]) --> Setup["Reset Accumulators & Arrays
    magneto_progress = 0"]
    Setup --> UserWait[/"User Rotates Device In Place Across Various Angles"/]
    
    UserWait --> LoopStart{"Read Sensor"}
    LoopStart --> Sample["Sample Accel (Gravity) & Mag Data"]
    
    Sample --> FindRegion["Normalize Accel Vector
    Calculate Dot Product with 12 Reference Vertices"]
    FindRegion --> BestMatch["Identify Current Orientation Region 0-11"]
    
    BestMatch --> CheckSaturated{"Region Samples >= 150?"}
    CheckSaturated -- Yes --> Reject["Reject Sample
    Flash LED if stuck"]
    Reject --> LoopStart
    
    CheckSaturated -- No --> Accumulate["Add Mag Data to Magneto Accumulator
    Increment mag_region_samples[Region]"]
    Accumulate --> UpdateCoverage["Update mag_region_coverage Bitfield"]
    
    UpdateCoverage --> CheckDone{"Are Criteria Met?
    Total >= 1000
    Regions == 12
    Every Region >= 80"}
    
    CheckDone -- No --> LoopStart
    CheckDone -- Yes --> MarkReady["Set magneto_progress Ready Flag"]
    
    MarkReady --> Compute["Run magneto_current_calibration
    Compute Soft/Hard Iron Matrix"]
    Compute --> Validate{"Validate Matrix:
    Offsets < 1.0
    Diagonals within 20%?"}
    
    Validate -- No --> Fail["Invalidate & Restore Previous Cal"]
    Validate -- Yes --> Success["Apply New Calibration
    Save to NVS Storage"]
    
    Success --> End(["Calibration Complete"])
    Fail --> End
```