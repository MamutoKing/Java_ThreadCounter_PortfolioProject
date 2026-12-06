# Java_ThreadCounter_PortfolioProject

Concurrency Concepts

For your Portfolio Project, you will demonstrate an understanding of the various concepts discussed in each module.

For the second part of your Portfolio Project, you will create a Java application that will exhibit concurrency concepts.

Your application should create two threads that will act as counters.

One thread should count up to 20. Once thread one reaches 20, then a second thread should be used to count down to 0.

For your created code, please provide a detailed analysis of appropriate concepts that could impact your application.

-----------------------------------------------------------------------------------------------------------------------------

Specifically, please address:

Performance issues with concurrency

Vulnerabilities exhibited with use of strings

Security of the data types exhibited.

------------------------------------------------------------------------------------------------------------------------------

Pseudocode:

CountUP Thread Class:

CLASS CountUpThread IMPLEMENTS Runnable

  Method run()
  
    DISPLAY "Thread 1 Starting"

    FOR counter = 0 TO 20

      DISPLAY "Thread 1 Count: " + counter

    END FOR

    DISPLAY "Thread 1 Complete"

  END METHOD

END CLASS

------------------------------------------------------------------------------------------------------------------

CountDownThread Class:

CLASS CountDownThread IMPLEMENTS Runnable

  Method run()

    DISPLAY "Thread 2 Starting"

    FOR counter = 20 DOWN TO 0

      DISPLAY "Thread 2 Count; " + counter

    END FOR

    DISPLAY "Thread 2 Complete"

  END METHOD

END CLASS

--------------------------------------------------------------------------------------------------------------------

Main Program:

BEGIN MAIN

  DISPLAY "---------------------------------------"
  
  DISPLAY "COncurrency Counter Demo"

  DISPLAY "---------------------------------------"

  TRY

    CREATE CountUpThread Runnable Object

    CREATE Thread1 Using CountUpThread Runnable
    
    START Thread1

    WAIT FOR Thread1 TO COMPLETE USING join()

    DISPLAY "Main Thread: Thread 1 has Finished."

    CREATE CountDownThread Runnable Object

    Create Thread 2 USING CountDownThread Runnable

    START Thread2

    WAIT FOR Thread2 TO COMPLETE USING Join()

    DISPLAY "Program Complete"

  CATCH Interrupted Exception

    DISPLAY "A thread interruption occured while waiting for a thread to complete."

    TERMINATE PROGRAM SAFELY

  END TRY

END MAIN

-------------------------------------------------------------------------------------------------------------------------

JAVA / C++ Analysis Outline:

--------------------------------------------------------------------------------------------------------------------------------

1.) Thread Creation

  C++ --> std::thread thread1(countUP);

  Java --> Thread thread1 = new Thread(new CountUpThread());

Difference:

  C++ can directly execute a function through std::thread.

  Java typically uses a Runnable Object Whose run() method is executed by a Thread.

---------------------------------------------------------------------------------------------------

2.) Object-Oriented Design

  C++ --> Functions can be used directly as thread tasks.

  Java --> Runnable classes encapsulate thread behavior.

Difference:

  Java's threading model is more explicitly object-oriented.

-------------------------------------------------------------------------------------------------------

3.) Exception Handling

  C++ --> join() does not require exception handling.

  Java --> join() may throw InterruptedException.

Difference:

  Java requires handling thread interruption, which improves reliability and encourages defensive programming.

--------------------------------------------------------------------------------------------------------------------

4.) Memory Management

  C++ --> Manual Management is possible

    Potential Risks:
    
      Memory leaks

      Dangling pointers

      Invalid memory access

  Java --> Garbage collection manages memory automatically.

Difference: 

  Java removes many memory-management vulnerabilities that exist in C++

------------------------------------------------------------------------------------------------------------------

5.) Security considerations

  C++ --> Pointer misuse, Buffer Overflows, Manual memory management errors

  Java --> Improper access control, Thread synchronization issue, Poor exception handling

Difference:

  Java protects against many low-level memory issues but still requires careful thread and access management.

-------------------------------------------------------------------------------------------------------------------------

6.) Concurrency Outcome

  For both C++ and Java Thread 1 completes before Thread 2 begins.

Result:

  Concurrency concepts are demonstrated.

  No significant performance gain is realized.

  Thread synchronization is intentionally used to satisfy the project requirements.

