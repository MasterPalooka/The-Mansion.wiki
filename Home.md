Welcome to the The-Mansion wiki!

The current main structure of the house will be 8x14 with a slanted T-Roof, the front will have a arch over the doors.

The two main doors will have a password needed to unlock the doors.

The house will have a system to turn off and on the lights.

Password Lock Code:
local side = "left"
local password = "123"
local opentime = 4
while true do
  term.clear()
  term.setCursorPos(1,1)
  write("Password: ")
  local input = read("#")
  if input == password then
    term.clear()
    term.setCursorPos(1,1)
    print("Buenos Dias")
    rs.setOutput(side,true)
    sleep(opentime)
    rs.setOutput(side,false)
  else  
    print("No Bueno")
    sleep(2)
  end
end