# Handover-Board
Hospital Wide Handover Sheet

This Excel sheet was created to enable collection of information from across five wards in a hospital to help inform unit wide decision making. Previously this information was collected and collated on a whiteboard and so required manual updating in person. The data was lost each day.

Moving to an electronic version enabled multiple users to update the sheet concurrently from remote locations while also allowing rapid changes to both the layout and the data collected to meet stakeholder preferences. Multiple redesigns and iterations were completed during the first four weeks of use.

The staffing section incorporates complex Excel formulas to automate staffing calculations. For example:

=SUM(Y5-(SUM(MID(U5,FIND("/",U5,1)+1,SUM((FIND("/",U5,(FIND("/",U5,1)+1))-FIND("/",U5,1))-1))-2)))

This formula extracts required staffing levels, which may vary within each ward over a 24-hour period, against current staffing levels. Automating these calculations provides a real-time overview of hospital-wide staffing capacity and associated operational risk.

Data validation rules were implemented to prevent invalid data being entered (i.e. the number of planned discharges or CRFD patients).

The use of a macro enabled only the required data-entry fields to be cleared, reducing the risk of warnings over attempts to delete protected fields, which occured frequently with manual deletion. 
