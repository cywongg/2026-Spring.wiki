~~~
Problems with Semaphores
• Incorrect use of semaphore operations:
• signal(mutex) … wait(mutex) results in no mutual exclusion
• wait(mutex) … wait(mutex) results in a deadlock
• Omitting:
• wait(mutex)
• signal(mutex)
• Both
Property of Penn Engineering
Monitors
• A high-level abstraction that provides a convenient and effective
mechanism for process synchronization
• Only one process may be active within the monitor at a time
monitor monitor-name
{
// shared variable declarations
procedure P1 (…) { … }
…
procedure Pn (…) {……}
Initialization code (…) { … }
…
}
}
Property of Penn Engineering
2
Schematic View of a Monitor
Shared Data
…
Procedures/Functions
Initialization
Code
Property of Penn Engineering
Example Monitor Code
monitor account {
int balance := 0
function withdraw(int amount) {
if amount < 0 then error "Amount may not be negative"
else if balance < amount then error "Insufficient funds"
else balance := balance - amount
}
function deposit(int amount) {
if amount < 0 then error "Amount may not be negative"
else balance := balance + amount
}
}
Property of Penn Engineering
3
Condition Variables
condition x, y;
• Two operations on a condition variable:
• x.wait()– a process that invokes the operation is blocked within an
internal queue for x
• x.signal()– resumes on of the processes (if any) that invoked wait(),
i.e. in the internal queue of x
Property of Penn Engineering
Monitor with Condition Variables
Shared Data
Queues associated
with x, y conditions
X
Y
…
operations
Initialization
Code
Property of Penn Engineering
4
Monitors
monitor ProducerConsumer
condition full, empty;
integer count;
procedure insert(item: integer);
begin
while count = N then wait(full);
insert_item(item);
count := count+1
if count = 1 then signal(empty)
end;
function remove:integer
begin
while count = 0 then wait(empty)
remove = remove_item;
count := count-1
if count = N-1 then signal(full)
end;
count := 0;
end monitor;
• Outline of producer-consumer problem
with monitors
• Only one monitor procedure active at one
time
• Buffer has Nslots
procedure producer;
begin
while true do
begin
item = produce_item;
ProducerConsumer.insert(item)
end;
end;
procedure consumer;
begin
while true do
begin
item = ProducerConsumer.remove;
consumer_item(item);
end
end;
~~~