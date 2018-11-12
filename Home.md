# Evaluation of the different average deque rate measurement techniques employed in PIE algorithm using Flent

### Pseudocode (PIE Deque Rate Estimation):
```c
deque(Packet packet) {

    //Start a measurement if we have enough data in the queue
    if (queue_.byte_length() >= DQ_THRESHOLD &&
        PIE->in_measurement_ == FALSE) {
           PIE->in_measurement_ = TRUE;
           PIE->measurement_start_ = now;
           PIE->dq_count_ = 0;
    }

    //Dequeue rate estimation
    if (PIE->in_measurement_ == TRUE) {
        PIE->dq_count_ = packet.size() + PIE->dq_count_;
        //Start a new measurement cycle if we have enough packets
        if ( PIE->dq_count_ >= DQ_THRESHOLD) {
            dq_time = now - PIE->measurement_start_;
               
            /*****************************************/
            /*                                       */
            /*                 PART A                */
            /*                                       */
            /*****************************************/

            //Setting the course of action for measurement cycle on the packet deque to follow
            if (queue_.byte_length() < DQ_THRESHOLD) {
                PIE->in_measurement_ = FALSE;
            } else {

                /*****************************************/
                /*                                       */
                /*                 PART B                */
                /*                                       */
                /*****************************************/

                PIE->measurement_start_ = now;
            }
        }
    }
}
```

_**Listed below are the different implementations of the Average Deque Rate Calculation:**_\
_(Different variations of the code snippets Part A & Part B in the aforementioned pseudocode give us different measurements of the average deque rate and queue delay.)_

### 1. Linux Implementation of PIE AQM - Version 1

>    **Part A:**
```c
    dq_rate = PIE->dq_count_/dq_time;
    if (PIE->avg_dq_rate_ == 0) {
        PIE->avg_dq_rate_ = dq_rate;
    } else {
        weight = 1/8;
        PIE->avg_dq_rate_ = dq_rate * weight +
           PIE->avg_dq_rate_ * (1 - weight);
    }
```

>    **Part B:**
```c
    PIE->dq_count_ = 0;
```

### 2. Linux Implementation of PIE AQM - Version 2

>    **Part A:**
```c
    dq_rate = PIE->dq_count_/dq_time;
    if (PIE->avg_dq_rate_ == 0) {
        PIE->avg_dq_rate_ = dq_rate;
    } else {
        weight = 1/8;
        PIE->avg_dq_rate_ = dq_rate * weight +
           PIE->avg_dq_rate_ * (1 - weight);
    }
```

>    **Part B:**
```c
    PIE->dq_count_ -= DQ_THRESHOLD;
```

### 3. PIE Paper Implementation of PIE AQM - Version 1

>    **Part A:**
```c
    dq_rate = PIE->dq_count_/dq_time;
    if (PIE->avg_dq_rate_ == 0) {
        PIE->avg_dq_rate_ = dq_rate;
    } else {
        weight = 1/4;
        PIE->avg_dq_rate_ = dq_rate * weight +
           PIE->avg_dq_rate_ * (1 - weight);
    }
```

>    **Part B:**
```c
    PIE->dq_count_ = 0;
```

### 4. PIE Paper Implementation of PIE AQM - Version 2

>    **Part A:**
```c
    dq_rate = PIE->dq_count_/dq_time;
    if (PIE->avg_dq_rate_ == 0) {
        PIE->avg_dq_rate_ = dq_rate;
    } else {
        weight = 1/4;
        PIE->avg_dq_rate_ = dq_rate * weight +
           PIE->avg_dq_rate_ * (1 - weight);
    }
```

>    **Part B:**
```c
    PIE->dq_count_ -= DQ_THRESHOLD;
```

### 5. RFC 8033 Implementation of PIE AQM - Version 1

>    **Part A:**
```c
    if (PIE->avg_dq_time_ == 0) {
        PIE->avg_dq_time_ = dq_time;
    } else {
        weight = DQ_THRESHOLD/2^16;
        PIE->avg_dq_time_ = dq_time * weight +
           PIE->avg_dq_time_ * (1 - weight);
    }
    PIE->avg_dq_rate_ = DQ_THRESHOLD/PIE->avg_dq_time_;
```

>    **Part B:**
```c
    PIE->dq_count_ = 0;
```

### 6. RFC 8033 Implementation of PIE AQM - Version 2

>    **Part A:**
```c
    if (PIE->avg_dq_time_ == 0) {
        PIE->avg_dq_time_ = dq_time;
    } else {
        weight = DQ_THRESHOLD/2^16;
        PIE->avg_dq_time_ = dq_time * weight +
           PIE->avg_dq_time_ * (1 - weight);
    }
    PIE->avg_dq_rate_ = DQ_THRESHOLD/PIE->avg_dq_time_;
```

>    **Part B:**
```c
    PIE->dq_count_ -= DQ_THRESHOLD;
```

### Graphs:

1. **For tcp_5up**

    >**Parameter under consideration:** _Average Deque Rate_

   ![Average Deque Rate Comparison across different versions of PIE for tcp_5up](https://github.com/RK02/Evaluation-of-the-different-deque-rate-measurement-techniques-employed-in-PIE-algorithm-using-Flent/blob/master/Results/tcp_5up_deq.png)
   
    >**Parameter under consideration:** _Queue Delay_

   ![Queue Delay Comparison across different versions of PIE for tcp_5up](https://github.com/RK02/Evaluation-of-the-different-deque-rate-measurement-techniques-employed-in-PIE-algorithm-using-Flent/blob/master/Results/tcp_5up_del.png)

2. **For tcp_50up**

    >**Parameter under consideration:** _Average Deque Rate_

   ![Average Deque Rate Comparison across different versions of PIE for tcp_50up](https://github.com/RK02/Evaluation-of-the-different-deque-rate-measurement-techniques-employed-in-PIE-algorithm-using-Flent/blob/master/Results/tcp_50up_deq.png)
   
    >**Parameter under consideration:** _Queue Delay_

   ![Queue Delay Comparison across different versions of PIE for tcp_50up](https://github.com/RK02/Evaluation-of-the-different-deque-rate-measurement-techniques-employed-in-PIE-algorithm-using-Flent/blob/master/Results/tcp_50up_del.png)

3. **For tcp_50udp**

    >**Parameter under consideration:** _Average Deque Rate_

   ![Average Deque Rate Comparison across different versions of PIE for tcp_50udp](https://github.com/RK02/Evaluation-of-the-different-deque-rate-measurement-techniques-employed-in-PIE-algorithm-using-Flent/blob/master/Results/tcp_50udp_deq.png)
   
    >**Parameter under consideration:** _Queue Delay_

   ![Queue Delay Comparison across different versions of PIE for tcp_50udp](https://github.com/RK02/Evaluation-of-the-different-deque-rate-measurement-techniques-employed-in-PIE-algorithm-using-Flent/blob/master/Results/tcp_50udp_del.png)


_(Things remaining - Talk about Dumbell Topology. Parameters used for Dumbell Topology. Why pseudo-interfaces are needed to run the test. Maybe talk a little about Flent (if needed).)_