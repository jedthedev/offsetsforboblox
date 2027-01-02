# RakNet::PeerVTable
Shift+F4 then Ctrl+F paste `RakNet::RakPeer::vftable` double click the line press x on the first line the code that loads it builds and destroys a rakpeer so it is the right table the address of the table is the offset 0x75B2A80

# RakNet::VTableSlotCount
Shift+F4 then Ctrl+F paste `RakNet::RakPeer::vftable` double click the line count the offset sub_ function entries from the top until the list stops and the next line is the info pointer of another table that count is 128

# RakNet::SendSlot
Shift+F4 then Ctrl+F paste `RakNet::RakPeer::vftable` double click the line count the entries from 0 entry 25 is the send function press G type 75B2B48 double click the name after offset u should see sub_3232B70 so the slot is 25

# RakNet::Send
Alt+B then `40 53 56 41 54 41 55 41 56 41 57 48 81 EC B8 00 00 00 48 8B 05 ?? ?? ?? ??` double click the result scroll up to the function u should find sub_3232B70 the offset is 0x3232B70

# RakNet::Dealloc
Alt+B then `48 85 D2 0F 84 ?? ?? ?? ?? 48 89 74 24 20 57 48 83 EC 20 80 7A 40 00` double click the result scroll up to the function u should find sub_3233560 the offset is 0x3233560

# RakNet::JobToPeerOff
Shift+F12 then search for Net Peer Send double click the line then press x then double click the code that uses the line scroll up then u should see sub_4E10B30 find the highlighted line the number inside the [ ] is the offset 0x1E0
