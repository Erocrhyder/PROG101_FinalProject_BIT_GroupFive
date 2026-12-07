# PROG101_FinalProject_BIT_GroupFive
A group collaboration repository created for a programming logic group project

# Project Title and Aim
## Clean Salone Waste Report System
The aim of the 'Clean Salone Waste Report System' as it is called is to collect reports or observations from observers in the community and passing these observations onto the authorities so that they may act upon it and prevent any future problems that could arise as a result of unaddressed waste, the system itself however is not capable of waste collection but rather only for collecting a report, storing it, and passing it onto authorities for further action to be taken as needed.

# Clean Salone Waste Report System Psuedocode
Function Main
    Declare String location, date, status, description, reportSubmission
    Declare Integer referenceNumber, wasteCategory, reportChoice

    Output "Welcome to the Clean Salone Waste Report System"
    Output "Do you wish to:" & ToChar(13) & "1. Submit a report" & ToChar(13) & "2. Check a report" & ToChar(13) & "3. Exit"
    Input reportChoice
    Assign referenceNumber = Random(999) + 1
    If reportChoice==1
        Output "You have chosen:" & ToChar(13) & "1. Submit a report"
        Output "To proceed, please enter the name of the location being reported (E.g, Hillstation)"
        Input location
        Output "What is the time at which this report is being made?"
        Input date
        Output "Please select the appropriate waste category assignment for your report:" & ToChar(13) & "1. Chemical Waste" & ToChar(13) & "2. Plastic" & ToChar(13) & "3. E-waste" & ToChar(13) & "4. Household waste"
        Input wasteCategory
        Output "Kindly provide a brief description in relation to your report, focusing on the state of the affected environment"
        Input description
        Output "Confirm report submission? (Yes/No)"
        Input reportSubmission
        While date=="" OR date==" " OR wasteCategory!=1 AND wasteCategory!=2 AND wasteCategory!=3 AND wasteCategory!=4 OR description=="" OR location=="" OR location==" "
            Output "An invalid or incomplete input was detected, please try again"
            Output "To proceed, please enter the name of the location being reported (E.g, Hillstation)"
            Input location
            Output "What is the time at which this report is being made?"
            Input date
            Output "Please select the appropriate waste category assignment for your report:" & ToChar(13) & "1. Chemical Waste" & ToChar(13) & "2. Plastic" & ToChar(13) & "3. E-waste" & ToChar(13) & "4. Household waste"
            Input wasteCategory
            Output "Kindly provide a brief description in relation to your report, focusing on the state of the affected environment"
            Input description
            Output "Confirm report submission? (Yes/No)"
            Input reportSubmission
        End
        If reportSubmission=="Yes" OR reportSubmission=="yes"
            Output "Report Submitted!"
        Else
            If reportSubmission!="No" AND reportSubmission!="no" AND reportSubmission!="Yes"
                While reportSubmission!="No" AND reportSubmission!="no" AND reportSubmission!="Yes" AND reportSubmission!="yes"
                    Output "An invalid input was detected, please try again"
                    Output "To proceed, please enter the name of the location being reported (E.g, Hillstation)"
                    Input location
                    Output "What is the time at which this report is being made?"
                    Input date
                    Output "Please select the appropriate waste category assignment for your report:" & ToChar(13) & "1. Chemical Waste" & ToChar(13) & "2. Plastic" & ToChar(13) & "3. E-waste" & ToChar(13) & "4. Household waste"
                    Input wasteCategory
                    Output "Kindly provide a brief description in relation to your report, focusing on the state of the affected environment"
                    Input description
                    Output "Confirm report submission? (Yes/No)"
                    Input reportSubmission
                End
            End
            While reportSubmission=="No" OR reportSubmission=="no"
                Output "Noted, kindly re-enter the appropriate information that is in accordance with your finalized report"
                Output "To proceed, please enter the name of the location being reported (E.g, Hillstation)"
                Input location
                Output "What is the time at which this report is being made?"
                Input date
                Output "Select a waste category assignment"
                Output "Choose the appropriate Waste category:" & ToChar(13) & "1. Chemical Waste" & ToChar(13) & "2. Plastic" & ToChar(13) & "3. E-waste" & ToChar(13) & "4. Household waste"
                Input wasteCategory
                Output "Provide a brief description"
                Input description
                Output "Confirm? (Yes/No)"
                Input reportSubmission
            End
            Output "Report Submitted!"
        End
        Assign status = "SUBMITTED"
        If wasteCategory==1
            Output "Location: " & location & ToChar(13) & "Date: " & date & ToChar(13) & "Waste Category: " & wasteCategory & ". Chemical Waste" & ToChar(13) & "Description: " & description & ToChar(13) & "Report Reference Number: " & "00" & referenceNumber & ToChar(13) & "Status: " & status
        Else
            If wasteCategory==2
                Output "Location: " & location & ToChar(13) & "Date: " & date & ToChar(13) & "Waste Category: " & wasteCategory & ". Plastic" & ToChar(13) & "Description: " & description & ToChar(13) & "Report Reference Number: " & "00" & referenceNumber & ToChar(13) & "Status: " & status
            Else
                If wasteCategory==3
                    Output "Location: " & location & ToChar(13) & "Date: " & date & ToChar(13) & "Waste Category: " & wasteCategory & ". E-waste" & ToChar(13) & "Description: " & description & ToChar(13) & "Report Reference Number: " & "00" & referenceNumber & ToChar(13) & "Status: " & status
                Else
                    If wasteCategory==4
                        Output "Location: " & location & ToChar(13) & "Date: " & date & ToChar(13) & "Waste Category: " & wasteCategory & ". Household waste" & ToChar(13) & "Description: " & description & ToChar(13) & "Reference Number: " & "00" & referenceNumber & ToChar(13) & "Status: " & status
                    End
                End
            End
        End
    Else
        If reportChoice==2
            Output "You have chosen:" & ToChar(13) & "2. Check a report"
            Output "Kindly input your desired location of choice"
            Input location
            Output "Location: " & location & ToChar(13) & "Date: 31 October, 2026" & ToChar(13) & " Report Reference Number: " & "00" & referenceNumber & ToChar(13) & "Status: DISPOSED"
        Else
            If reportChoice==3
                Output "You have chosen: 3. Exit"
            Else
                Output "No such entry, try again next time"
            End
        End
    End
    Output "Thank you for using the Clean Salone Waste Report System"
End
