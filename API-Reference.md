#### Initialization

Function Name | Description
--- | ---
`initUsingToday` | Today is used as date
`initUsingDate:` | Using custom `NSDate` as date
`initUsingYear:month:day:` | Use year, month, and day as date
`initUsingYear:month:day:hour:minute:second:` | set date time each components explicitly as date
`initUsingString:` | init using date with string value
`initUsingString:withFormat:` | using date string with format for parsing it
`initUsingSeconds:` | initializing date using seconds

#### Manipulation

Function Name | Description
--- | ---
`previousDay` | get previous day
`previousDays:` | get previous __x__ days
`nextDay` | get next day
`nextDays:` | get next __x__ days
`previousWeek` | get previous week
`previousWeeks:` | get previous __x__ weeks
`nextWeek` | get next week
`nextWeeks:` | get next __x__ weeks
`previousMonth` | get previous month
`previousMonths:` | get previous __x__ months
`nextMonth` | get next month
`nextMonths:` | get next __x__ months
`previousYear` | get previous year
`previousYears:` | get previous __x__ years
`nextYear` | get next year
`nextYears:` | get next __x__ years
`firstDayOfMonth` | get first day of current month
`lastDayOfMonth` | get last day of current month
`firstMonthOfYear` | get first month of current year
`lastMonthOfYear` | get last month of current year
`previousDayOfDayName:` | get __x__ previous day that name equal to `NVDayUnit`
`nextDayOfDayName:` | get __x__ next day that name equal to `NVDayUnit`

#### Config

Function Name | Description
--- | ---
`zeroTime` | make hour:minute:second value to 00:00:00
`dateFormatUsingString` | set default datetime format that used by `NVDate`
`dateFormatUsingStyle` | set default date format using `NSDateFormatterStyle`
`timeFormatUsingStyle` | set default time format using `NSDateFormatterStyle`
`year` | set current year
`month` | set current month
`week` | set current week start from first month
`day` | set current day
`hour` | set current hour
`minute` | set current minute
`second` | set current second

#### Result

Function Name | Result Type | Description
--- | :---: | ---
`date` | `NSDate` | get `NSDate` value 
`stringValue` | `NSString` | get string value using default date format
`stringValueWithFormat:` | `NSString` | get string value using custom date format
`isCurrentDayName:` | `BOOL` | detect if current day is equal selected `NVDayUnit` 
`isCurrentMonthName:` | `BOOL` | detect if current month is equal selected `NVMonthUnit` 
`dateFormatUsingString` | `NSString` | get default datetime format that used by `NVDate`
`dateFormatUsingStyle` | `NSDateFormatterStyle` | get default date format using `NSDateFormatterStyle`
`timeFormatUsingStyle` | `NSDateFormatterStyle` | get default time format using `NSDateFormatterStyle`
`year` | `NSInteger` | get current year
`month` | `NSInteger` | get current month
`week` | `NSInteger` | get current week start from first month
`day` | `NSInteger` | get current day
`hour` | `NSInteger` | get current hour
`minute` | `NSInteger` | get current minute
`second` | `NSInteger` | get current second
`timeZone` | `NSTimeZone` | get current timezone, by default it will return local timezone