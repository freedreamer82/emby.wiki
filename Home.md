# Welcome to EMBY

sorry Wiki is in progress... 


# EMBY String

ADD DESCRIPTION 

## Create

	//create emby string:
	auto myString = EmbyLibs::String();                           // ->
    auto myString = EmbyLibs::String("example");                  // -> example
    auto myString = EmbyLibs::String("this is an example", 7);    // -> this is
    auto myString = EmbyLibs::String(5, 'e');                     // -> eeeee
	  
## Assign

	//assign value to emby string
	auto myString = EmbyLibs::String();
	myString = EmbyLibs::String("example1");                       // -> "example1"
	myString = "example2";                                         // -> "example2"
	myString = 'e';                                                // -> "e"


## Copy and Swap

    //copy emby string from another: 
    auto myString = EmbyLibs::String("example");
    auto myStringCopy = EmbyLibs::String(myString);               // -> "example"
    auto myStringCopy = EmbyLibs::String(myString, 2);            // -> "ample"
    auto myStringCopy = EmbyLibs::String(myString, 2, 3);         // -> "amp"

## Clear And Empty

    //copy emby string from another: 
    auto myString = EmbyLibs::String("example");
    auto myStringCopy = EmbyLibs::String(myString);               // -> "example"
    auto myStringCopy = EmbyLibs::String(myString, 2);            // -> "ample"
    auto myStringCopy = EmbyLibs::String(myString, 2, 3);         // -> "amp"


## Append 

    auto myString = EmbyLibs::String("example");
    
    //append emby string:
    myString.append(EmbyLibs::String("-apple"));                // -> example-apple
    myString.append(EmbyLibs::String("-apple"), 2, 3);          // -> exampleppl

    //append C string            
    myString.append("-apple")                                   // -> example-apple
    myString.append("-apple", 3)                                // -> example-ap

	//append char
	myString.append(5, 'x')                                     // -> examplexxxxx   
    
  
## Insert, Erase and Replace 
TODO

## Find
TODO

## Compare
TODO
 
## Size - Length - Capacity

    auto myString = EmbyLibs::String("example");
	
	//size and length are equals
	myString.size()                   // -> 7
	myString.length()                 // -> 7
	
	//
	

# EMBY Console

ADD DESCRIPTION 

## Create
Create Emby Console:

	   Console(EmbyLog::LogMask mask, bool askLogin = true);
	   Console(bool askLogin = true);
	   
 - **mask**: set log level for the current console
 - **askLogin**: set or unset login step at console start
 
## Configuration
Set login:

    void askLogin(bool askLogin);
 - **askLogin**: set or unset login step at console start    

Set welcome message
		

    void setWelcomeMsg(char const* msg);

 - **msg**: welcome text after login
 
Set console type, default Serial
		

    void setType(Console::Type type)
    
    enum class Type : uint8_t  
	{  
		  Serial,  
		  Telnet,  
		  Can,  
		  Usb,  
		  Bluetooth,  
		  Mqtt,  
		  Wifi,  
		  Custom,  
	};
	
		

 - **type**: type of console
 
## Commands

The emby console already implements some standard commands such as help, logs. clear, uptime...
all custom commands can be set as follows

	 void setApplicationCommands(ConsoleCommands* commands)
	   
 - **ConsoleCommands***: commands

ConsoleCommands is an abstract class and the method to extend is:

    handler(Console& console, char const* command, char const* const* args, int argsNo) = 0;

 This is an example of the implementation of two custom command: reboot and time

    class CustomConsoleCommands : public EmbyConsole::ConsoleCommands 
    {
	    public:
		CustomConsoleCommands();
		
		private:
		EmbyConsole::CommandErrorCode handler(EmbyConsole::Console& console,  
											char const* command,  
											char const* const* args,  
											int argsNo) override
		{
			if (std::strcmp(command, "reboot") == 0)  
			{  
				 EmbySystem::reboot();  
				 return EmbyConsole::NO_ERR; 
			}
			else if (std::strcmp(command, "time") == 0)
			{
				EmbyTime::DateTime dateTime;  
				EmbyTime::Clock::get().getTime(dateTime);  
				EmbyTime::TimeStamp s;  
				EmbyTime::DateTime::getTimeStamp(s, dateTime);  
				
				console.printf("date UTC ts: %d ", s);  
				console.printf("%d/%d/%d, %d:%d:%d",  
				dateTime.getDate().getDay(),  
				dateTime.getDate().getMonth(),  
				dateTime.getDate().getYear(),    
				dateTime.getTime().getHours(),  
				dateTime.getTime().getMinutes(),  
				dateTime.getTime().getSeconds());  
				console.println();
				return EmbyConsole::NO_ERR; 
			}
			
		return EmbyConsole::CMD_NOT_FOUND;	
				
		}
    } 

