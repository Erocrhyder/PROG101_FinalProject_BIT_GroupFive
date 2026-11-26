# PROG101_FinalProject_BIT_GroupFive
A group collaboration repository created for a programming logic group project

# Group Project Waste Report System Psuedocode
Function Main
    Declare String location, date, status, Description, reportSubmission
    Declare Integer ReferenceNumber, WasteCategory, ReportChoice

    Output "Welcome to the Clean Salone Waste Report System"
    Output "Do you wish to:" & ToChar(13) & "1. Submit a report" & ToChar(13) & "2. Check a report" & ToChar(13) & "3. Exit"
    Input ReportChoice
    If ReportChoice==1
        Output "You have chosen:" & ToChar(13) & "1. Submit a report"
        Output "To proceed, please enter the name of the location being reported (E.g, Hillstation)"
        Input location
        Output "What is the time at which this report is being made?"
        Input date
        Output "Please select the appropriate waste category assignment for your report:" & ToChar(13) & "1. Chemical Waste" & ToChar(13) & "2. Plastic" & ToChar(13) & "3. E-waste" & ToChar(13) & "4. Household waste"
        Input WasteCategory
        Output "Kindly provide a brief description in relation to your report, focusing on the state of the affected environment"
        Input Description
        Output "Confirm report submission? (Yes/No)"
        Input reportSubmission
        If reportSubmission=="Yes"
            Output "Report Submitted!"
        Else
            While reportSubmission=="No"
                Output "Noted, kindly fill the blank spaces below by entering the appropriate information that is in accordance with your desired final report"
                Output "Location: ...." & ToChar(13) & "Date: ...."
                Input location
                Input date
                Output "Select a waste category assignment"
                Output "Choose the appropriate Waste category:" & ToChar(13) & "1. Chemical Waste" & ToChar(13) & "2. Plastic" & ToChar(13) & "3. E-waste" & ToChar(13) & "4. Household waste"
                Input WasteCategory
                Output "Provide a brief description"
                Input Description
                Output "Confirm? (Yes/No)"
                Input reportSubmission
            End
            Output "Report Submitted!"
        End
        Assign status = "SUBMITTED"
        If WasteCategory==1
            Output "Location: " & location & ToChar(13) & "Date: " & date & ToChar(13) & "Waste Category: " & WasteCategory & ". Chemical Waste" & ToChar(13) & "Description: " & Description & ToChar(13) & "Report Reference Number: " & "006" & ToChar(13) & "Status: " & status
        Else
            If WasteCategory==2
                Output "Location: " & location & ToChar(13) & "Date: " & date & ToChar(13) & "Waste Category: " & WasteCategory & ". Plastic" & ToChar(13) & "Description: " & Description & ToChar(13) & "Report Reference Number: " & "010" & ToChar(13) & "Status: " & status
            Else
                If WasteCategory==3
                    Output "Location: " & location & ToChar(13) & "Date: " & date & ToChar(13) & "Waste Category: " & WasteCategory & ". E-waste" & ToChar(13) & "Description: " & Description & ToChar(13) & "Report Reference Number: " & "005" & ToChar(13) & "Status: " & status
                Else
                    If WasteCategory==4
                        Output "Location: " & location & ToChar(13) & "Date: " & date & ToChar(13) & "Waste Category: " & WasteCategory & ". Household waste" & ToChar(13) & "Description: " & Description & ToChar(13) & "Reference Number: " & "008" & ToChar(13) & "Status: " & status
                    Else
                        Output "No such entry. Try again next time"
                    End
                End
            End
        End
    Else
        If ReportChoice==2
            Output "You have chosen: 2. Check a report"
            Output "Kindly input your desired location of choice"
            Input location
            Output "Location: " & location & ToChar(13) & "Date Observed: 31 October, 2026" & ToChar(13) & " Report Reference Number: " & "003" & ToChar(13) & "Status: DISPOSED"
        Else
            If ReportChoice==3
                Output "You have chosen: 3. Exit"
            Else
                Output "No such entry, try again next time"
            End
        End
    End
    Output "Thank you for using the Clean Salone Waste Report System"
End

