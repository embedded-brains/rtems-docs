% SPDX-License-Identifier: CC-BY-SA-4.0

% Copyright (C) 2024 Mohamed Hassan
% Copyright (C) 2017 Kuan-Hsun Chen
% Copyright (C) 2008, 2026 embedded brains GmbH & Co. KG
% Copyright (C) 1988, 2017 On-Line Applications Research Corporation (OAR)

% This file is part of the RTEMS quality process and was automatically
% generated.  If you find something that needs to be fixed or
% worded better please post a report or patch to an RTEMS mailing list
% or raise a bug report:
%
% https://www.rtems.org/bugs.html
%
% For information on updating and regenerating please refer to the How-To
% section in the Software Requirements Engineering chapter of the
% RTEMS Software Engineering manual.  The manual is provided as a part of
% a release.  For development sources please refer to the online
% documentation at:
%
% https://docs.rtems.org

```{index} RTEMS Data Types
```

```{index} data types
```

(RTEMSDataTypes)=

# RTEMS Data Types

(RTEMSDataTypesIntroduction)=

## Introduction

This chapter contains a complete list of the RTEMS primitive data types in
alphabetical order. This is intended to be an overview and the user is
encouraged to look at the appropriate chapters in the manual for more
information about the usage of the various data types.

(RTEMSDataTypesListOfDataTypes)=

## List of Data Types

The following is a complete list of the RTEMS primitive data types in
alphabetical order:

% Generated from spec:/rtems/io/if/bsp-output-char-function-type

```{index} BSP_output_char_function_type
```

(InterfaceBSPOutputCharFunctionType)=

### BSP_output_char_function_type

Polled character output functions shall have this type.

% Generated from spec:/rtems/io/if/bsp-polling-getchar-function-type

```{index} BSP_polling_getchar_function_type
```

(InterfaceBSPPollingGetcharFunctionType)=

### BSP_polling_getchar_function_type

Polled character input functions shall have this type.

% Generated from spec:/rtems/stackchk/if/reporter-handler

```{index} Stack_checker_Reporter_handler
```

(InterfaceStackCheckerReporterHandler)=

### Stack_checker_Reporter_handler

Stack checker reporters shall have this type.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

The first parameter is the thread whose stack failed a check. The second
parameter is {c:macro}`true` if the {term}`stack checker pattern area` of this
stack holds the pattern, otherwise it is {c:macro}`false`. The application
configuration option `CONFIGURE_STACK_CHECKER_REPORTER` selects the reporter.

% Generated from spec:/rtems/timer/if/classes

```{index} Timer_Classes
```

(InterfaceTimerClasses)=

### Timer_Classes

The timer class indicates how the timer was most recently fired.

```{eval-rst}
.. rubric:: ENUMERATORS:
```

TIMER_DORMANT
: This timer class indicates that the timer was never in use.

TIMER_INTERVAL
: This timer class indicates that the timer is currently in use as an interval
  timer which will fire in the context of the clock tick {term}`ISR`.

TIMER_INTERVAL_ON_TASK
: This timer class indicates that the timer is currently in use as an interval
  timer which will fire in the context of the Timer Server task.

TIMER_TIME_OF_DAY
: This timer class indicates that the timer is currently in use as an time of
  day timer which will fire in the context of the clock tick {term}`ISR`.

TIMER_TIME_OF_DAY_ON_TASK
: This timer class indicates that the timer is currently in use as an time of
  day timer which will fire in the context of the Timer Server task.

% Generated from spec:/rtems/config/if/api-table

```{index} rtems_api_configuration_table
```

(InterfaceRtemsApiConfigurationTable)=

### rtems_api_configuration_table

This structure contains a summary of the Classic API configuration.

```{eval-rst}
.. rubric:: MEMBERS:
```

maximum_tasks
: This member contains the maximum number of Classic API Tasks configured for
  this application. See {ref}`CONFIGURE_MAXIMUM_TASKS`.

notepads_enabled
: This member is true, if the Classic API Notepads are enabled, otherwise it is
  false.

maximum_timers
: This member contains the maximum number of Classic API Timers configured for
  this application. See {ref}`CONFIGURE_MAXIMUM_TIMERS`.

maximum_semaphores
: This member contains the maximum number of Classic API Semaphores configured
  for this application. See {ref}`CONFIGURE_MAXIMUM_SEMAPHORES`.

maximum_message_queues
: This member contains the maximum number of Classic API Message Queues
  configured for this application. See {ref}`CONFIGURE_MAXIMUM_MESSAGE_QUEUES`.

maximum_partitions
: This member contains the maximum number of Classic API Partitions configured
  for this application. See {ref}`CONFIGURE_MAXIMUM_PARTITIONS`.

maximum_regions
: This member contains the maximum number of Classic API Regions configured for
  this application. See {ref}`CONFIGURE_MAXIMUM_REGIONS`.

maximum_ports
: This member contains the maximum number of Classic API Dual-Ported Memories
  configured for this application. See {ref}`CONFIGURE_MAXIMUM_PORTS`.

maximum_periods
: This member contains the maximum number of Classic API Rate Monotonic Periods
  configured for this application. See {ref}`CONFIGURE_MAXIMUM_PERIODS`.

maximum_barriers
: This member contains the maximum number of Classic API Barriers configured
  for this application. See {ref}`CONFIGURE_MAXIMUM_BARRIERS`.

number_of_initialization_tasks
: This member contains the number of Classic API Initialization Tasks
  configured for this application. See {ref}`CONFIGURE_RTEMS_INIT_TASKS_TABLE`.

User_initialization_tasks_table
: This member contains the pointer to Classic API Initialization Tasks Table of
  this application. See {ref}`CONFIGURE_RTEMS_INIT_TASKS_TABLE`.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

Use {ref}`InterfaceRtemsConfigurationGetRtemsApiConfiguration` to get the
configuration table.

% Generated from spec:/rtems/signal/if/asr

```{index} rtems_asr
```

(InterfaceRtemsAsr)=

### rtems_asr

This type defines the return type of routines which are used to process
asynchronous signals.

```{eval-rst}
.. rubric:: NOTES:
```

This type can be used to document asynchronous signal routines in the source
code.

% Generated from spec:/rtems/signal/if/asr-entry

```{index} rtems_asr_entry
```

(InterfaceRtemsAsrEntry)=

### rtems_asr_entry

This type defines the prototype of routines which are used to process
asynchronous signals.

% Generated from spec:/rtems/fatal/if/assert-context

```{index} rtems_assert_context
```

(InterfaceRtemsAssertContext)=

### rtems_assert_context

This structure provides the context in which an assertion failed.

```{eval-rst}
.. rubric:: MEMBERS:
```

file
: This member provides the file name of the source code file containing the
  failed assertion statement.

line
: This member provides the line number in the source code file containing the
  failed assertion statement.

function
: This member provides the function name containing the failed assertion
  statement.

failed_expression
: This member provides the expression of the failed assertion statement.

% Generated from spec:/rtems/attr/if/attribute

```{index} rtems_attribute
```

(InterfaceRtemsAttribute)=

### rtems_attribute

This type represents Classic API attributes.

```{eval-rst}
.. rubric:: NOTES:
```

Attributes are primarily used when creating objects.

% Generated from spec:/rtems/counter/if/ticks

```{index} rtems_counter_ticks
```

(InterfaceRtemsCounterTicks)=

### rtems_counter_ticks

This unsigned integer type represents counter values.

% Generated from spec:/rtems/io/if/device-driver

```{index} rtems_device_driver
```

(InterfaceRtemsDeviceDriver)=

### rtems_device_driver

This type shall be used in device driver entry declarations and definitions.

```{eval-rst}
.. rubric:: NOTES:
```

Device driver entries return an {c:type}`rtems_status_code` status code. This
type definition helps to document device driver entries in the source code.

% Generated from spec:/rtems/io/if/device-driver-entry

```{index} rtems_device_driver_entry
```

(InterfaceRtemsDeviceDriverEntry)=

### rtems_device_driver_entry

Device driver entries shall have this type.

% Generated from spec:/rtems/io/if/device-major-number

```{index} rtems_device_major_number
```

(InterfaceRtemsDeviceMajorNumber)=

### rtems_device_major_number

This integer type represents the major number of devices.

```{eval-rst}
.. rubric:: NOTES:
```

The major number of a device is determined by
{ref}`InterfaceRtemsIoRegisterDriver` and the application configuration (see
{ref}`CONFIGURE_MAXIMUM_DRIVERS`) .

% Generated from spec:/rtems/io/if/device-minor-number

```{index} rtems_device_minor_number
```

(InterfaceRtemsDeviceMinorNumber)=

### rtems_device_minor_number

This integer type represents the minor number of devices.

```{eval-rst}
.. rubric:: NOTES:
```

The minor number of devices is managed by the device driver.

% Generated from spec:/rtems/io/if/driver-address-table

```{index} rtems_driver_address_table
```

(InterfaceRtemsDriverAddressTable)=

### rtems_driver_address_table

This structure contains the device driver entries.

```{eval-rst}
.. rubric:: MEMBERS:
```

initialization_entry
: This member is the device driver initialization entry. This entry is called
  by {ref}`InterfaceRtemsIoInitialize`.

open_entry
: This member is the device driver open entry. This entry is called by
  {ref}`InterfaceRtemsIoOpen`.

close_entry
: This member is the device driver close entry. This entry is called by
  {ref}`InterfaceRtemsIoClose`.

read_entry
: This member is the device driver read entry. This entry is called by
  {ref}`InterfaceRtemsIoRead`.

write_entry
: This member is the device driver write entry. This entry is called by
  {ref}`InterfaceRtemsIoWrite`.

control_entry
: This member is the device driver control entry. This entry is called by
  {ref}`InterfaceRtemsIoControl`.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

This structure is used to register a device driver via
{ref}`InterfaceRtemsIoRegisterDriver`.

% Generated from spec:/rtems/event/if/set

```{index} rtems_event_set
```

(InterfaceRtemsEventSet)=

### rtems_event_set

This integer type represents a bit field which can hold exactly 32 individual
events.

% Generated from spec:/rtems/fatal/if/exception-frame

```{index} rtems_exception_frame
```

(InterfaceRtemsExceptionFrame)=

### rtems_exception_frame

This structure represents an architecture-dependent exception frame.

% Generated from spec:/rtems/userext/if/table

```{index} rtems_extensions_table
```

(InterfaceRtemsExtensionsTable)=

### rtems_extensions_table

The extensions table contains a set of extensions which may be registered in
the system through the {ref}`CONFIGURE_INITIAL_EXTENSIONS` application
configuration option or the {ref}`InterfaceRtemsExtensionCreate` directive.

% Generated from spec:/rtems/userext/if/fatal-code

```{index} rtems_fatal_code
```

(InterfaceRtemsFatalCode)=

### rtems_fatal_code

This integer type represents system termination codes.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

This integer type is large enough to store a 32-bit integer or a pointer.

```{eval-rst}
.. rubric:: NOTES:
```

The interpretation of a system termination code depends on the system
termination source, see {ref}`InterfaceRtemsFatalSource`.

% Generated from spec:/rtems/userext/if/fatal

```{index} rtems_fatal_extension
```

(InterfaceRtemsFatalExtension)=

### rtems_fatal_extension

Fatal extensions are invoked when the system should terminate.

```{eval-rst}
.. rubric:: PARAMETERS:
```

`source`
: This parameter is the system termination source. The source indicates the
  component which caused the system termination request, see
  {ref}`InterfaceRtemsFatalSource`. The system termination code may provide
  additional information related to the system termination request.

`always_set_to_false`
: This parameter is a value equal to {c:macro}`false`.

`code`
: This parameter is the system termination code. This value must be interpreted
  with respect to the source.

```{eval-rst}
.. rubric:: NOTES:
```

The fatal extensions are invoked in {term}`extension forward order` and with
maskable interrupts disabled.

The fatal extension should be extremely careful with respect to the RTEMS
directives it calls. Depending on the system termination source, the system may
be in an undefined and corrupt state.

It is recommended to register fatal extensions through
{term}`initial extension sets`, see {ref}`CONFIGURE_INITIAL_EXTENSIONS`.

% Generated from spec:/rtems/userext/if/fatal-source

```{index} rtems_fatal_source
```

(InterfaceRtemsFatalSource)=

### rtems_fatal_source

This enumeration represents system termination sources.

```{eval-rst}
.. rubric:: NOTES:
```

The system termination code may provide additional information depending on the
system termination source, see {ref}`InterfaceRtemsFatalCode`.

% Generated from spec:/rtems/workspace/if/heap-statistics

```{index} rtems_heap_statistics
```

(InterfaceRtemsHeapStatistics)=

### rtems_heap_statistics

This structure contains the statistics of a heap.

```{eval-rst}
.. rubric:: MEMBERS:
```

lifetime_allocated
: This member contains the number of bytes which the heap allocated since its
  initialization.

lifetime_freed
: This member contains the number of bytes which the heap freed since its
  initialization.

size
: This member contains the size in bytes of the memory areas which the heap
  manages.

free_size
: This member contains the number of free bytes of the heap. The red-black tree
  heap keeps the descriptors of up to one more slab than it needs. An
  allocation and a free at the bound of its reserve therefore do not carve and
  free a slab each time. After the free of all blocks of a load, the free size
  of this heap may stay below the free size before the load. The difference is
  at most the size of one slab of descriptors. A slab which the heap drains
  stays used until later frees complete the drain. Until then, the difference
  is at most the size of two slabs.

largest_free_size
: This member contains the size in bytes of the largest free block of the heap.
  The size of a block in the processor bins of the C Program Heap does not
  count for this member.

min_free_size
: This member contains the least number of free bytes of the heap since its
  initialization.

free_blocks
: This member contains the number of free blocks of the heap.

max_free_blocks
: This member contains the largest number of free blocks of the heap since its
  initialization.

used_blocks
: This member contains the number of used blocks of the heap.

allocs
: This member contains the number of successful allocations since the
  initialization of the heap. An allocation from a bin of a processor block of
  the red-black tree heap is not in the count.

failed_allocs
: This member contains the number of failed allocations since the
  initialization of the heap.

frees
: This member contains the number of successful frees since the initialization
  of the heap. A free to a bin of a processor block of the red-black tree heap
  is not in the count.

resizes
: This member contains the number of successful resizes since the
  initialization of the heap.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

The heap which serves {c:func}`malloc`, the RTEMS Workspace and each region
provide these statistics.

% Generated from spec:/rtems/type/if/id

```{index} rtems_id
```

(InterfaceRtemsId)=

### rtems_id

This type represents RTEMS object identifiers.

% Generated from spec:/rtems/task/if/initialization-table

```{index} rtems_initialization_tasks_table
```

(InterfaceRtemsInitializationTasksTable)=

### rtems_initialization_tasks_table

This structure defines the properties of the Classic API user initialization
task.

```{eval-rst}
.. rubric:: MEMBERS:
```

name
: This member defines the task name.

stack_size
: This member defines the task stack size in bytes.

initial_priority
: This member defines the initial task priority.

attribute_set
: This member defines the attribute set of the task.

entry_point
: This member defines the entry point of the task.

mode_set
: This member defines the initial modes of the task.

argument
: This member defines the entry point argument of the task.

% Generated from spec:/rtems/intr/if/attributes

```{index} rtems_interrupt_attributes
```

(InterfaceRtemsInterruptAttributes)=

### rtems_interrupt_attributes

This structure provides the attributes of an interrupt vector.

```{eval-rst}
.. rubric:: MEMBERS:
```

is_maskable
: This member is true, if the interrupt vector is maskable by
  {ref}`InterfaceRtemsInterruptLocalDisable`, otherwise it is false. Interrupt
  vectors which are not maskable by {ref}`InterfaceRtemsInterruptLocalDisable`
  should be used with care since they cannot use most operating system
  services.

can_enable
: This member is true, if the interrupt vector can be enabled by
  {ref}`InterfaceRtemsInterruptVectorEnable`, otherwise it is false. When an
  interrupt vector can be enabled, this means that the enabled state can always
  be changed from disabled to enabled. For an interrupt vector which can be
  enabled it follows that it may be enabled.

maybe_enable
: This member is true, if the interrupt vector may be enabled by
  {ref}`InterfaceRtemsInterruptVectorEnable`, otherwise it is false. When an
  interrupt vector may be enabled, this means that the enabled state may be
  changed from disabled to enabled. The requested enabled state change should
  be checked by {ref}`InterfaceRtemsInterruptVectorIsEnabled`. Some interrupt
  vectors may be optionally available and cannot be enabled on a particular
  {term}`target`.

can_disable
: This member is true, if the interrupt vector can be disabled by
  {ref}`InterfaceRtemsInterruptVectorDisable`, otherwise it is false. When an
  interrupt vector can be disabled, this means that the enabled state can be
  changed from enabled to disabled. For an interrupt vector which can be
  disabled it follows that it may be disabled.

maybe_disable
: This member is true, if the interrupt vector may be disabled by
  {ref}`InterfaceRtemsInterruptVectorDisable`, otherwise it is false. When an
  interrupt vector may be disabled, this means that the enabled state may be
  changed from enabled to disabled. The requested enabled state change should
  be checked by {ref}`InterfaceRtemsInterruptVectorIsEnabled`. Some interrupt
  vectors may be always enabled and cannot be disabled on a particular
  {term}`target`.

can_raise
: This member is true, if the interrupt vector can be raised by
  {ref}`InterfaceRtemsInterruptRaise`, otherwise it is false.

can_raise_on
: This member is true, if the interrupt vector can be raised on a processor by
  {ref}`InterfaceRtemsInterruptRaiseOn`, otherwise it is false.

can_clear
: This member is true, if the interrupt vector can be cleared by
  {ref}`InterfaceRtemsInterruptClear`, otherwise it is false.

cleared_by_acknowledge
: This member is true, if the pending status of the interrupt associated with
  the interrupt vector is cleared by an interrupt acknowledge from the
  processor, otherwise it is false.

can_get_affinity
: This member is true, if the affinity set of the interrupt vector can be
  obtained by {ref}`InterfaceRtemsInterruptGetAffinity`, otherwise it is false.

can_set_affinity
: This member is true, if the affinity set of the interrupt vector can be set
  by {ref}`InterfaceRtemsInterruptSetAffinity`, otherwise it is false.

can_be_triggered_by_message
: This member is true, if the interrupt associated with the interrupt vector
  can be triggered by a message. Interrupts may be also triggered by signals,
  {ref}`InterfaceRtemsInterruptRaise`, or
  {ref}`InterfaceRtemsInterruptRaiseOn`. Examples for message triggered
  interrupts are the PCIe MSI/MSI-X and the ARM GICv3 Locality-specific
  Peripheral Interrupts (LPI).

trigger_signal
: This member describes the trigger signal of the interrupt associated with the
  interrupt vector. Interrupts are normally triggered by signals which indicate
  an interrupt request from a peripheral. Interrupts may be also triggered by
  messages, {ref}`InterfaceRtemsInterruptRaise`, or
  {ref}`InterfaceRtemsInterruptRaiseOn`.

can_get_priority
: This member is true, if the priority of the interrupt vector can be obtained
  by {ref}`InterfaceRtemsInterruptGetPriority`, otherwise it is false.

can_set_priority
: This member is true, if the priority of the interrupt vector can be set by
  {ref}`InterfaceRtemsInterruptSetPriority`, otherwise it is false.

maximum_priority
: This member represents the maximum priority value of the interrupt vector. By
  convention, the minimum priority value is zero. Lower priority values shall
  be associated with a higher importance. The higher the priority value, the
  less important is the service of the associated interrupt vector. Where
  nested interrupts are supported, interrupts with a lower priority value may
  preempt other interrupts having a higher priority value.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

The {ref}`InterfaceRtemsInterruptGetAttributes` directive may be used to obtain
the attributes of an interrupt vector.

% Generated from spec:/rtems/intr/if/entry

```{index} rtems_interrupt_entry
```

(InterfaceRtemsInterruptEntry)=

### rtems_interrupt_entry

This structure represents an interrupt entry.

```{eval-rst}
.. rubric:: MEMBERS:
```

Members of the type shall not be accessed directly by the application.

```{eval-rst}
.. rubric:: NOTES:
```

This structure shall be treated as an opaque data type from the {term}`API`
point of view. Members shall not be accessed directly. An entry may be
initialized by {ref}`InterfaceRTEMSINTERRUPTENTRYINITIALIZER` or
{ref}`InterfaceRtemsInterruptEntryInitialize`. It may be installed for an
interrupt vector with {ref}`InterfaceRtemsInterruptEntryInstall` and removed
from an interrupt vector by {ref}`InterfaceRtemsInterruptEntryRemove`.

% Generated from spec:/rtems/intr/if/handler

```{index} rtems_interrupt_handler
```

(InterfaceRtemsInterruptHandler)=

### rtems_interrupt_handler

Interrupt handler routines shall have this type.

% Generated from spec:/rtems/intr/if/level

```{index} rtems_interrupt_level
```

(InterfaceRtemsInterruptLevel)=

### rtems_interrupt_level

This integer type represents interrupt levels.

% Generated from spec:/rtems/intr/if/lock

```{index} rtems_interrupt_lock
```

(InterfaceRtemsInterruptLock)=

### rtems_interrupt_lock

This structure represents an ISR lock.

```{eval-rst}
.. rubric:: NOTES:
```

Lock objects are only needed in some RTEMS build configurations, for example
where the SMP support is enabled. The
{c:macro}`RTEMS_INTERRUPT_LOCK_NEEDS_OBJECT` constant can be used to determine
whether a lock object is needed or not. This may help to reduce the memory
demands of an application. All lock operations do not use the lock object
parameter if lock objects are not needed.

```c
#include <rtems.h>

#if RTEMS_INTERRUPT_LOCK_NEEDS_OBJECT
rtems_interrupt_lock lock = RTEMS_INTERRUPT_LOCK_INITIALIZER( "name" );
#endif

struct s {
#if RTEMS_INTERRUPT_LOCK_NEEDS_OBJECT
  rtems_interrupt_lock lock;
#endif
  int foobar;
};
```

% Generated from spec:/rtems/intr/if/lock-context

```{index} rtems_interrupt_lock_context
```

(InterfaceRtemsInterruptLockContext)=

### rtems_interrupt_lock_context

This structure provides an ISR lock context for acquire and release pairs.

% Generated from spec:/rtems/intr/if/per-handler-routine

```{index} rtems_interrupt_per_handler_routine
```

(InterfaceRtemsInterruptPerHandlerRoutine)=

### rtems_interrupt_per_handler_routine

Visitor routines invoked by {ref}`InterfaceRtemsInterruptHandlerIterate` shall
have this type.

% Generated from spec:/rtems/intr/if/server-action

```{index} rtems_interrupt_server_action
```

(InterfaceRtemsInterruptServerAction)=

### rtems_interrupt_server_action

This structure represents an interrupt server action.

```{eval-rst}
.. rubric:: MEMBERS:
```

Members of the type shall not be accessed directly by the application.

```{eval-rst}
.. rubric:: NOTES:
```

This structure shall be treated as an opaque data type from the {term}`API`
point of view. Members shall not be accessed directly.

% Generated from spec:/rtems/intr/if/server-config

```{index} rtems_interrupt_server_config
```

(InterfaceRtemsInterruptServerConfig)=

### rtems_interrupt_server_config

This structure defines an interrupt server configuration.

```{eval-rst}
.. rubric:: MEMBERS:
```

Members of the type shall not be accessed directly by the application.

```{eval-rst}
.. rubric:: NOTES:
```

See also {ref}`InterfaceRtemsInterruptServerCreate`.

% Generated from spec:/rtems/intr/if/server-control

```{index} rtems_interrupt_server_control
```

(InterfaceRtemsInterruptServerControl)=

### rtems_interrupt_server_control

This structure represents an interrupt server.

```{eval-rst}
.. rubric:: MEMBERS:
```

Members of the type shall not be accessed directly by the application.

```{eval-rst}
.. rubric:: NOTES:
```

This structure shall be treated as an opaque data type from the {term}`API`
point of view. Members shall not be accessed directly. The structure is
initialized by {ref}`InterfaceRtemsInterruptServerCreate` and maintained by the
interrupt server support.

% Generated from spec:/rtems/intr/if/server-entry

```{index} rtems_interrupt_server_entry
```

(InterfaceRtemsInterruptServerEntry)=

### rtems_interrupt_server_entry

This structure represents an interrupt server entry.

```{eval-rst}
.. rubric:: MEMBERS:
```

Members of the type shall not be accessed directly by the application.

```{eval-rst}
.. rubric:: NOTES:
```

This structure shall be treated as an opaque data type from the {term}`API`
point of view. Members shall not be accessed directly. An entry is initialized
by {ref}`InterfaceRtemsInterruptServerEntryInitialize` and destroyed by
{ref}`InterfaceRtemsInterruptServerEntryDestroy`. Interrupt server actions can
be prepended to the entry by {ref}`InterfaceRtemsInterruptServerActionPrepend`.
The entry is submitted to be serviced by
{ref}`InterfaceRtemsInterruptServerEntrySubmit`.

% Generated from spec:/rtems/intr/if/server-request

```{index} rtems_interrupt_server_request
```

(InterfaceRtemsInterruptServerRequest)=

### rtems_interrupt_server_request

This structure represents an interrupt server request.

```{eval-rst}
.. rubric:: MEMBERS:
```

Members of the type shall not be accessed directly by the application.

```{eval-rst}
.. rubric:: NOTES:
```

This structure shall be treated as an opaque data type from the {term}`API`
point of view. Members shall not be accessed directly. A request is initialized
by {ref}`InterfaceRtemsInterruptServerRequestInitialize` and destroyed by
{ref}`InterfaceRtemsInterruptServerRequestDestroy`. The interrupt vector of the
request can be set by {ref}`InterfaceRtemsInterruptServerRequestSetVector`. The
request is submitted to be serviced by
{ref}`InterfaceRtemsInterruptServerRequestSubmit`.

% Generated from spec:/rtems/intr/if/signal-variant

```{index} rtems_interrupt_signal_variant
```

(InterfaceRtemsInterruptSignalVariant)=

### rtems_interrupt_signal_variant

This enumeration provides interrupt trigger signal variants.

```{eval-rst}
.. rubric:: ENUMERATORS:
```

RTEMS_INTERRUPT_UNSPECIFIED_SIGNAL
: This interrupt signal variant indicates that the interrupt trigger signal is
  unspecified.

RTEMS_INTERRUPT_NO_SIGNAL
: This interrupt signal variant indicates that the interrupt cannot be
  triggered by a signal.

RTEMS_INTERRUPT_SIGNAL_LEVEL_LOW
: This interrupt signal variant indicates that the interrupt is triggered by a
  low level signal.

RTEMS_INTERRUPT_SIGNAL_LEVEL_HIGH
: This interrupt signal variant indicates that the interrupt is triggered by a
  high level signal.

RTEMS_INTERRUPT_SIGNAL_EDGE_FALLING
: This interrupt signal variant indicates that the interrupt is triggered by a
  falling edge signal.

RTEMS_INTERRUPT_SIGNAL_EDGE_RAISING
: This interrupt signal variant indicates that the interrupt is triggered by a
  raising edge signal.

% Generated from spec:/rtems/type/if/interval

```{index} rtems_interval
```

(InterfaceRtemsInterval)=

### rtems_interval

This type represents clock tick intervals.

% Generated from spec:/rtems/intr/if/isr

```{index} rtems_isr
```

(InterfaceRtemsIsr)=

### rtems_isr

This type defines the return type of interrupt service routines.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

This type can be used to document interrupt service routines in the source
code.

% Generated from spec:/rtems/intr/if/isr-entry

```{index} rtems_isr_entry
```

(InterfaceRtemsIsrEntry)=

### rtems_isr_entry

Interrupt service routines installed by {ref}`InterfaceRtemsInterruptCatch`
shall have this type.

% Generated from spec:/rtems/message/if/config

```{index} rtems_message_queue_config
```

(InterfaceRtemsMessageQueueConfig)=

### rtems_message_queue_config

This structure defines the configuration of a message queue constructed by
{ref}`InterfaceRtemsMessageQueueConstruct`.

```{eval-rst}
.. rubric:: MEMBERS:
```

name
: This member defines the name of the message queue.

maximum_pending_messages
: This member defines the maximum number of pending messages supported by the
  message queue.

maximum_message_size
: This member defines the maximum message size supported by the message queue.

storage_area
: This member shall point to the message buffer storage area begin. The message
  buffer storage area for the message queue shall be an array of the type
  defined by {ref}`InterfaceRTEMSMESSAGEQUEUEBUFFER` with a maximum message
  size equal to the maximum message size of this configuration.

storage_size
: This member defines size of the message buffer storage area in bytes.

storage_free
: This member defines the optional handler to free the message buffer storage
  area. It is called when the message queue is deleted. It is called from task
  context under protection of the object allocator lock. It is allowed to call
  {c:func}`free` in this handler. If handler is
  [NULL](https://en.cppreference.com/w/c/types/NULL), then no action will be
  performed.

attributes
: This member defines the attributes of the message queue.

% Generated from spec:/rtems/mode/if/mode

```{index} rtems_mode
```

(InterfaceRtemsMode)=

### rtems_mode

This type represents a Classic API task mode set.

% Generated from spec:/rtems/type/if/mp-packet-classes

```{index} rtems_mp_packet_classes
```

(InterfaceRtemsMpPacketClasses)=

### rtems_mp_packet_classes

This enumeration defines the MPCI packet classes.

% Generated from spec:/rtems/type/if/mpci-entry

```{index} rtems_mpci_entry
```

(InterfaceRtemsMpciEntry)=

### rtems_mpci_entry

MPCI handler routines shall have this return type.

% Generated from spec:/rtems/type/if/mpci-get-packet-entry

```{index} rtems_mpci_get_packet_entry
```

(InterfaceRtemsMpciGetPacketEntry)=

### rtems_mpci_get_packet_entry

MPCI get packet routines shall have this type.

% Generated from spec:/rtems/type/if/mpci-initialization-entry

```{index} rtems_mpci_initialization_entry
```

(InterfaceRtemsMpciInitializationEntry)=

### rtems_mpci_initialization_entry

MPCI initialization routines shall have this type.

% Generated from spec:/rtems/type/if/mpci-receive-packet-entry

```{index} rtems_mpci_receive_packet_entry
```

(InterfaceRtemsMpciReceivePacketEntry)=

### rtems_mpci_receive_packet_entry

MPCI receive packet routines shall have this type.

% Generated from spec:/rtems/type/if/mpci-return-packet-entry

```{index} rtems_mpci_return_packet_entry
```

(InterfaceRtemsMpciReturnPacketEntry)=

### rtems_mpci_return_packet_entry

MPCI return packet routines shall have this type.

% Generated from spec:/rtems/type/if/mpci-send-packet-entry

```{index} rtems_mpci_send_packet_entry
```

(InterfaceRtemsMpciSendPacketEntry)=

### rtems_mpci_send_packet_entry

MPCI send packet routines shall have this type.

% Generated from spec:/rtems/type/if/mpci-table

```{index} rtems_mpci_table
```

(InterfaceRtemsMpciTable)=

### rtems_mpci_table

This type represents the user-provided MPCI control.

% Generated from spec:/rtems/type/if/multiprocessing-table

```{index} rtems_multiprocessing_table
```

(InterfaceRtemsMultiprocessingTable)=

### rtems_multiprocessing_table

This type represents the user-provided MPCI configuration.

% Generated from spec:/rtems/type/if/name

```{index} rtems_name
```

(InterfaceRtemsName)=

### rtems_name

This type represents Classic API object names.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

It is an unsigned 32-bit integer which can be treated as a numeric value or
initialized using {ref}`InterfaceRtemsBuildName` to encode four ASCII
characters. A value of zero may have a special meaning in some directives.

% Generated from spec:/rtems/object/if/api-class-information

```{index} rtems_object_api_class_information
```

(InterfaceRtemsObjectApiClassInformation)=

### rtems_object_api_class_information

This structure is used to return information to the application about the
objects configured for a specific API/Class combination.

```{eval-rst}
.. rubric:: MEMBERS:
```

minimum_id
: This member contains the minimum valid object identifier for this class.

maximum_id
: This member contains the maximum valid object identifier for this class.

maximum
: This member contains the maximum number of active objects configured for this
  class.

auto_extend
: This member is true, if this class is configured for automatic object
  extension, otherwise it is false.

unallocated
: This member contains the number of currently inactive objects of this class.

% Generated from spec:/rtems/option/if/option

```{index} rtems_option
```

(InterfaceRtemsOption)=

### rtems_option

This type represents a Classic API directive option set.

% Generated from spec:/rtems/type/if/packet-prefix

```{index} rtems_packet_prefix
```

(InterfaceRtemsPacketPrefix)=

### rtems_packet_prefix

This type represents the prefix found at the beginning of each MPCI packet sent
between nodes.

% Generated from spec:/rtems/io/if/print-printer

```{index} rtems_print_printer
```

(InterfaceRtemsPrintPrinter)=

### rtems_print_printer

Printer handlers shall have this type.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

Functions of this type can be plugged in to certain reporting routines to
redirect the output.

Use the RTEMS Print interface to call these functions. Do not directly use
them.

If the user provides their own printer, then they may redirect those reports as
they see fit.

% Generated from spec:/rtems/io/if/printer

```{index} rtems_printer
```

(InterfaceRtemsPrinter)=

### rtems_printer

This structure represents a printer handler with an associated printer context.

```{eval-rst}
.. rubric:: MEMBERS:
```

context
: This member references the printer context used for the printer.

printer
: This member references the printer handler.

% Generated from spec:/rtems/io/if/printer-task-context

```{index} rtems_printer_task_context
```

(InterfaceRtemsPrinterTaskContext)=

### rtems_printer_task_context

This structure provides the context of a printer task.

```{eval-rst}
.. rubric:: MEMBERS:
```

Members of the type shall not be accessed directly by the application.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

Use {c:func}`rtems_printer_task_initialize` and the setter directives to set up
the context.

% Generated from spec:/rtems/ratemon/if/period-states

```{index} rtems_rate_monotonic_period_states
```

(InterfaceRtemsRateMonotonicPeriodStates)=

### rtems_rate_monotonic_period_states

This enumeration defines the states in which a period may be.

```{eval-rst}
.. rubric:: ENUMERATORS:
```

RATE_MONOTONIC_INACTIVE
: This status indicates the period is off the watchdog chain, and has never
  been initialized.

RATE_MONOTONIC_ACTIVE
: This status indicates the period is on the watchdog chain, and running. The
  owner may be executing or blocked waiting on another object.

RATE_MONOTONIC_EXPIRED
: This status indicates the period is off the watchdog chain, and has expired.
  The owner may still execute and has taken too much time to complete this
  iteration of the period.

% Generated from spec:/rtems/ratemon/if/period-statistics

```{index} rtems_rate_monotonic_period_statistics
```

(InterfaceRtemsRateMonotonicPeriodStatistics)=

### rtems_rate_monotonic_period_statistics

This structure provides the statistics of a period.

```{eval-rst}
.. rubric:: MEMBERS:
```

count
: This member contains the number of periods executed.

missed_count
: This member contains the number of periods missed.

min_cpu_time
: This member contains the least amount of processor time used in a period.

max_cpu_time
: This member contains the highest amount of processor time used in a period.

total_cpu_time
: This member contains the total amount of processor time used in a period.

min_wall_time
: This member contains the least amount of {term}`CLOCK_MONOTONIC` time used in
  a period.

max_wall_time
: This member contains the highest amount of {term}`CLOCK_MONOTONIC` time used
  in a period.

total_wall_time
: This member contains the total amount of {term}`CLOCK_MONOTONIC` time used in
  a period.

% Generated from spec:/rtems/ratemon/if/period-status

```{index} rtems_rate_monotonic_period_status
```

(InterfaceRtemsRateMonotonicPeriodStatus)=

### rtems_rate_monotonic_period_status

This structure provides the detailed status of a period.

```{eval-rst}
.. rubric:: MEMBERS:
```

owner
: This member contains the identifier of the owner task of the period.

state
: This member contains the state of the period.

since_last_period
: For an inactive period, this member is zero. Otherwise, it contains the
  {term}`CLOCK_MONOTONIC` time elapsed since the last invocation of
  {ref}`InterfaceRtemsRateMonotonicPeriod`.

executed_since_last_period
: For an inactive period, this member is zero. Otherwise, it contains the
  processor time consumed by the owner task since the last invocation of
  {ref}`InterfaceRtemsRateMonotonicPeriod`.

postponed_jobs_count
: This member contains the count of jobs which are not released yet.

% Generated from spec:/rtems/record/if/context

```{index} rtems_record_context
```

(InterfaceRtemsRecordContext)=

### rtems_record_context

This structure provides a context to add and commit record items.

```{eval-rst}
.. rubric:: MEMBERS:
```

control
: This member references the record control of the processor.

head
: This member contains the head index.

now
: This member contains the time event of the context.

level
: This member contains the interrupt level.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

Only the record context directives shall access the members of the structure.

% Generated from spec:/rtems/record/if/data

```{index} rtems_record_data
```

(InterfaceRtemsRecordData)=

### rtems_record_data

This integer type holds the data of a record item.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

The type can hold a 32-bit integer and a pointer.

% Generated from spec:/rtems/record/if/dump-base64-zlib-context

```{index} rtems_record_dump_base64_zlib_context
```

(InterfaceRtemsRecordDumpBase64ZlibContext)=

### rtems_record_dump_base64_zlib_context

This structure provides the context of record dumps with zlib compression and
base64 encoding.

```{eval-rst}
.. rubric:: MEMBERS:
```

put_char
: This member references the handler which outputs a character.

arg
: This member contains the argument of the handler.

out
: This member contains the count of buffered bytes.

buf
: This member contains the buffer of the base64 encoding.

stream
: This member contains the zlib stream.

mem_begin
: This member references the begin of the free memory area for zlib.

mem_available
: This member contains the size of the free memory area for zlib in bytes.

mem
: This member provides the memory area for zlib.

% Generated from spec:/rtems/record/if/dump-chunk

```{index} rtems_record_dump_chunk
```

(InterfaceRtemsRecordDumpChunk)=

### rtems_record_dump_chunk

Record dump handlers which output a chunk of data shall have this type.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

The `arg` parameter is the argument passed to {c:func}`rtems_record_dump`. The
`data` parameter references the begin of the chunk. The `length` parameter is
the length of the chunk in bytes.

% Generated from spec:/rtems/record/if/event

```{index} rtems_record_event
```

(InterfaceRtemsRecordEvent)=

### rtems_record_event

This enumeration defines the record events.

```{eval-rst}
.. rubric:: ENUMERATORS:
```

- `RTEMS_RECORD_EMPTY`

- `RTEMS_RECORD_VERSION`

- `RTEMS_RECORD_ARCH`

- `RTEMS_RECORD_BSP`

- `RTEMS_RECORD_FREQUENCY`

- `RTEMS_RECORD_MULTILIB`

- `RTEMS_RECORD_PER_CPU_COUNT`

- `RTEMS_RECORD_PER_CPU_DISCARD`

- `RTEMS_RECORD_PER_CPU_OVERFLOW`

- `RTEMS_RECORD_PROCESSOR`

- `RTEMS_RECORD_PROCESSOR_MAXIMUM`

- `RTEMS_RECORD_THREAD_ID`

- `RTEMS_RECORD_THREAD_NAME`

- `RTEMS_RECORD_TIME_ADJUSTMENT`

- `RTEMS_RECORD_TOOLS`

- `RTEMS_RECORD_UNRELIABLE_TIME`

- `RTEMS_RECORD_VERSION_CONTROL_KEY`

- `RTEMS_RECORD_ACCEPT_ENTRY`

- `RTEMS_RECORD_ACCEPT_EXIT`

- `RTEMS_RECORD_ADDRESS`

- `RTEMS_RECORD_ALIGNED_ALLOC_ENTRY`

- `RTEMS_RECORD_ALIGNED_ALLOC_EXIT`

- `RTEMS_RECORD_ARG_0`

- `RTEMS_RECORD_ARG_1`

- `RTEMS_RECORD_ARG_2`

- `RTEMS_RECORD_ARG_3`

- `RTEMS_RECORD_ARG_4`

- `RTEMS_RECORD_ARG_5`

- `RTEMS_RECORD_ARG_6`

- `RTEMS_RECORD_ARG_7`

- `RTEMS_RECORD_ARG_8`

- `RTEMS_RECORD_ARG_9`

- `RTEMS_RECORD_BIND_ENTRY`

- `RTEMS_RECORD_BIND_EXIT`

- `RTEMS_RECORD_BUFFER`

- `RTEMS_RECORD_CALLER`

- `RTEMS_RECORD_CALLOC_ENTRY`

- `RTEMS_RECORD_CALLOC_EXIT`

- `RTEMS_RECORD_CHOWN_ENTRY`

- `RTEMS_RECORD_CHOWN_EXIT`

- `RTEMS_RECORD_CLOSE_ENTRY`

- `RTEMS_RECORD_CLOSE_EXIT`

- `RTEMS_RECORD_CONNECT_ENTRY`

- `RTEMS_RECORD_CONNECT_EXIT`

- `RTEMS_RECORD_ETHER_INPUT`

- `RTEMS_RECORD_ETHER_OUTPUT`

- `RTEMS_RECORD_ERRNO`

- `RTEMS_RECORD_FATAL_CODE`

- `RTEMS_RECORD_FATAL_SOURCE`

- `RTEMS_RECORD_FCHMOD_ENTRY`

- `RTEMS_RECORD_FCHMOD_EXIT`

- `RTEMS_RECORD_FCNTL_ENTRY`

- `RTEMS_RECORD_FCNTL_EXIT`

- `RTEMS_RECORD_FDATASYNC_ENTRY`

- `RTEMS_RECORD_FDATASYNC_EXIT`

- `RTEMS_RECORD_FREE_ENTRY`

- `RTEMS_RECORD_FREE_EXIT`

- `RTEMS_RECORD_FSTAT_ENTRY`

- `RTEMS_RECORD_FSTAT_EXIT`

- `RTEMS_RECORD_FSYNC_ENTRY`

- `RTEMS_RECORD_FSYNC_EXIT`

- `RTEMS_RECORD_FTRUNCATE_ENTRY`

- `RTEMS_RECORD_FTRUNCATE_EXIT`

- `RTEMS_RECORD_FUNCTION_ENTRY`

- `RTEMS_RECORD_FUNCTION_EXIT`

- `RTEMS_RECORD_GETSOCKOPT_ENTRY`

- `RTEMS_RECORD_GETSOCKOPT_EXIT`

- `RTEMS_RECORD_HEAP_ALLOC`

- `RTEMS_RECORD_HEAP_FREE`

- `RTEMS_RECORD_HEAP_SIZE`

- `RTEMS_RECORD_HEAP_USAGE`

- `RTEMS_RECORD_INTERRUPT_ENTRY`

- `RTEMS_RECORD_INTERRUPT_EXIT`

- `RTEMS_RECORD_INTERRUPT_INSTALL`

- `RTEMS_RECORD_INTERRUPT_REMOVE`

- `RTEMS_RECORD_INTERRUPT_SERVER_ENTRY`

- `RTEMS_RECORD_INTERRUPT_SERVER_EXIT`

- `RTEMS_RECORD_INTERRUPT_SERVER_INSTALL`

- `RTEMS_RECORD_INTERRUPT_SERVER_MOVE`

- `RTEMS_RECORD_INTERRUPT_SERVER_REMOVE`

- `RTEMS_RECORD_INTERRUPT_SERVER_TRIGGER`

- `RTEMS_RECORD_IOCTL_ENTRY`

- `RTEMS_RECORD_IOCTL_EXIT`

- `RTEMS_RECORD_IP6_INPUT`

- `RTEMS_RECORD_IP6_OUTPUT`

- `RTEMS_RECORD_IP_INPUT`

- `RTEMS_RECORD_IP_OUTPUT`

- `RTEMS_RECORD_ISR_DISABLE`

- `RTEMS_RECORD_ISR_ENABLE`

- `RTEMS_RECORD_ISR_LOCK_ACQUIRE_ENTRY`

- `RTEMS_RECORD_ISR_LOCK_ACQUIRE_EXIT`

- `RTEMS_RECORD_ISR_LOCK_ADDRESS`

- `RTEMS_RECORD_ISR_LOCK_DESTROY`

- `RTEMS_RECORD_ISR_LOCK_INITIALIZE`

- `RTEMS_RECORD_ISR_LOCK_NAME`

- `RTEMS_RECORD_ISR_LOCK_RELEASE`

- `RTEMS_RECORD_KEVENT_ENTRY`

- `RTEMS_RECORD_KEVENT_EXIT`

- `RTEMS_RECORD_KQUEUE_ENTRY`

- `RTEMS_RECORD_KQUEUE_EXIT`

- `RTEMS_RECORD_LENGTH`

- `RTEMS_RECORD_LINE`

- `RTEMS_RECORD_LINK_ENTRY`

- `RTEMS_RECORD_LINK_EXIT`

- `RTEMS_RECORD_LISTEN_ENTRY`

- `RTEMS_RECORD_LISTEN_EXIT`

- `RTEMS_RECORD_LSEEK_ENTRY`

- `RTEMS_RECORD_LSEEK_EXIT`

- `RTEMS_RECORD_MALLOC_ENTRY`

- `RTEMS_RECORD_MALLOC_EXIT`

- `RTEMS_RECORD_MEMORY`

- `RTEMS_RECORD_MKNOD_ENTRY`

- `RTEMS_RECORD_MKNOD_EXIT`

- `RTEMS_RECORD_MMAP_ENTRY`

- `RTEMS_RECORD_MMAP_EXIT`

- `RTEMS_RECORD_MOUNT_ENTRY`

- `RTEMS_RECORD_MOUNT_EXIT`

- `RTEMS_RECORD_OPEN_ENTRY`

- `RTEMS_RECORD_OPEN_EXIT`

- `RTEMS_RECORD_PAGE_ALLOC`

- `RTEMS_RECORD_PAGE_FREE`

- `RTEMS_RECORD_POLL_ENTRY`

- `RTEMS_RECORD_POLL_EXIT`

- `RTEMS_RECORD_POSIX_MEMALIGN_ENTRY`

- `RTEMS_RECORD_POSIX_MEMALIGN_EXIT`

- `RTEMS_RECORD_READ_ENTRY`

- `RTEMS_RECORD_READ_EXIT`

- `RTEMS_RECORD_READLINK_ENTRY`

- `RTEMS_RECORD_READLINK_EXIT`

- `RTEMS_RECORD_READV_ENTRY`

- `RTEMS_RECORD_READV_EXIT`

- `RTEMS_RECORD_REALLOC_ENTRY`

- `RTEMS_RECORD_REALLOC_EXIT`

- `RTEMS_RECORD_RECV_ENTRY`

- `RTEMS_RECORD_RECV_EXIT`

- `RTEMS_RECORD_RECVFROM_ENTRY`

- `RTEMS_RECORD_RECVFROM_EXIT`

- `RTEMS_RECORD_RECVMSG_ENTRY`

- `RTEMS_RECORD_RECVMSG_EXIT`

- `RTEMS_RECORD_REGISTERS`

- `RTEMS_RECORD_RENAME_ENTRY`

- `RTEMS_RECORD_RENAME_EXIT`

- `RTEMS_RECORD_RETURN_0`

- `RTEMS_RECORD_RETURN_1`

- `RTEMS_RECORD_RETURN_2`

- `RTEMS_RECORD_RETURN_3`

- `RTEMS_RECORD_RETURN_4`

- `RTEMS_RECORD_RETURN_5`

- `RTEMS_RECORD_RETURN_6`

- `RTEMS_RECORD_RETURN_7`

- `RTEMS_RECORD_RETURN_8`

- `RTEMS_RECORD_RETURN_9`

- `RTEMS_RECORD_RTEMS_BARRIER_CREATE`

- `RTEMS_RECORD_RTEMS_BARRIER_DELETE`

- `RTEMS_RECORD_RTEMS_BARRIER_RELEASE`

- `RTEMS_RECORD_RTEMS_BARRIER_WAIT`

- `RTEMS_RECORD_RTEMS_CALLOC_ENTRY`

- `RTEMS_RECORD_RTEMS_CALLOC_EXIT`

- `RTEMS_RECORD_RTEMS_EVENT_RECEIVE`

- `RTEMS_RECORD_RTEMS_EVENT_SEND`

- `RTEMS_RECORD_RTEMS_EVENT_SYSTEM_RECEIVE`

- `RTEMS_RECORD_RTEMS_EVENT_SYSTEM_SEND`

- `RTEMS_RECORD_RTEMS_MALLOC_ENTRY`

- `RTEMS_RECORD_RTEMS_MALLOC_EXIT`

- `RTEMS_RECORD_RTEMS_MESSAGE_QUEUE_BROADCAST`

- `RTEMS_RECORD_RTEMS_MESSAGE_QUEUE_CREATE`

- `RTEMS_RECORD_RTEMS_MESSAGE_QUEUE_DELETE`

- `RTEMS_RECORD_RTEMS_MESSAGE_QUEUE_FLUSH`

- `RTEMS_RECORD_RTEMS_MESSAGE_QUEUE_RECEIVE`

- `RTEMS_RECORD_RTEMS_MESSAGE_QUEUE_SEND`

- `RTEMS_RECORD_RTEMS_MESSAGE_QUEUE_URGENT`

- `RTEMS_RECORD_RTEMS_PARTITION_CREATE`

- `RTEMS_RECORD_RTEMS_PARTITION_DELETE`

- `RTEMS_RECORD_RTEMS_PARTITION_GET_BUFFER`

- `RTEMS_RECORD_RTEMS_PARTITION_RETURN_BUFFER`

- `RTEMS_RECORD_RTEMS_RATE_MONOTONIC_CANCEL`

- `RTEMS_RECORD_RTEMS_RATE_MONOTONIC_CREATE`

- `RTEMS_RECORD_RTEMS_RATE_MONOTONIC_DELETE`

- `RTEMS_RECORD_RTEMS_RATE_MONOTONIC_PERIOD`

- `RTEMS_RECORD_RTEMS_SEMAPHORE_CREATE`

- `RTEMS_RECORD_RTEMS_SEMAPHORE_DELETE`

- `RTEMS_RECORD_RTEMS_SEMAPHORE_FLUSH`

- `RTEMS_RECORD_RTEMS_SEMAPHORE_OBTAIN`

- `RTEMS_RECORD_RTEMS_SEMAPHORE_RELEASE`

- `RTEMS_RECORD_RTEMS_TIMER_CANCEL`

- `RTEMS_RECORD_RTEMS_TIMER_CREATE`

- `RTEMS_RECORD_RTEMS_TIMER_DELETE`

- `RTEMS_RECORD_RTEMS_TIMER_FIRE_AFTER`

- `RTEMS_RECORD_RTEMS_TIMER_FIRE_WHEN`

- `RTEMS_RECORD_RTEMS_TIMER_RESET`

- `RTEMS_RECORD_RTEMS_TIMER_SERVER_FIRE_AFTER`

- `RTEMS_RECORD_RTEMS_TIMER_SERVER_FIRE_WHEN`

- `RTEMS_RECORD_SBWAIT_ENTRY`

- `RTEMS_RECORD_SBWAIT_EXIT`

- `RTEMS_RECORD_SBWAKEUP_ENTRY`

- `RTEMS_RECORD_SBWAKEUP_EXIT`

- `RTEMS_RECORD_SCHEDULER_ADD_PROCESSOR`

- `RTEMS_RECORD_SCHEDULER_ASK_FOR_HELP`

- `RTEMS_RECORD_SCHEDULER_BLOCK`

- `RTEMS_RECORD_SCHEDULER_CANCEL_JOB`

- `RTEMS_RECORD_SCHEDULER_ID`

- `RTEMS_RECORD_SCHEDULER_MAP_PRIORITY`

- `RTEMS_RECORD_SCHEDULER_NAME`

- `RTEMS_RECORD_SCHEDULER_PIN`

- `RTEMS_RECORD_SCHEDULER_RECONSIDER_HELP_REQUEST`

- `RTEMS_RECORD_SCHEDULER_RELEASE_JOB`

- `RTEMS_RECORD_SCHEDULER_REMOVE_PROCESSOR`

- `RTEMS_RECORD_SCHEDULER_SCHEDULE`

- `RTEMS_RECORD_SCHEDULER_SET_AFFINITY`

- `RTEMS_RECORD_SCHEDULER_TICK`

- `RTEMS_RECORD_SCHEDULER_UNBLOCK`

- `RTEMS_RECORD_SCHEDULER_UNMAP_PRIORITY`

- `RTEMS_RECORD_SCHEDULER_UNPIN`

- `RTEMS_RECORD_SCHEDULER_UPDATE_PRIORITY`

- `RTEMS_RECORD_SCHEDULER_WITHDRAW_NODE`

- `RTEMS_RECORD_SCHEDULER_YIELD`

- `RTEMS_RECORD_SELECT_ENTRY`

- `RTEMS_RECORD_SELECT_EXIT`

- `RTEMS_RECORD_SEND_ENTRY`

- `RTEMS_RECORD_SEND_EXIT`

- `RTEMS_RECORD_SENDMSG_ENTRY`

- `RTEMS_RECORD_SENDMSG_EXIT`

- `RTEMS_RECORD_SENDTO_ENTRY`

- `RTEMS_RECORD_SENDTO_EXIT`

- `RTEMS_RECORD_SETSOCKOPT_ENTRY`

- `RTEMS_RECORD_SETSOCKOPT_EXIT`

- `RTEMS_RECORD_SHUTDOWN_ENTRY`

- `RTEMS_RECORD_SHUTDOWN_EXIT`

- `RTEMS_RECORD_SOABORT_ENTRY`

- `RTEMS_RECORD_SOABORT_EXIT`

- `RTEMS_RECORD_SOACCEPT_ENTRY`

- `RTEMS_RECORD_SOACCEPT_EXIT`

- `RTEMS_RECORD_SOALLOC_ENTRY`

- `RTEMS_RECORD_SOALLOC_EXIT`

- `RTEMS_RECORD_SOBINDAT_ENTRY`

- `RTEMS_RECORD_SOBINDAT_EXIT`

- `RTEMS_RECORD_SOBIND_ENTRY`

- `RTEMS_RECORD_SOBIND_EXIT`

- `RTEMS_RECORD_SOCKET_ENTRY`

- `RTEMS_RECORD_SOCKET_EXIT`

- `RTEMS_RECORD_SOCLOSE_ENTRY`

- `RTEMS_RECORD_SOCLOSE_EXIT`

- `RTEMS_RECORD_SOCONNECT2_ENTRY`

- `RTEMS_RECORD_SOCONNECT2_EXIT`

- `RTEMS_RECORD_SOCONNECTAT_ENTRY`

- `RTEMS_RECORD_SOCONNECTAT_EXIT`

- `RTEMS_RECORD_SOCREATE_ENTRY`

- `RTEMS_RECORD_SOCREATE_EXIT`

- `RTEMS_RECORD_SODEALLOC_ENTRY`

- `RTEMS_RECORD_SODEALLOC_EXIT`

- `RTEMS_RECORD_SODISCONNECT_ENTRY`

- `RTEMS_RECORD_SODISCONNECT_EXIT`

- `RTEMS_RECORD_SOFREE_ENTRY`

- `RTEMS_RECORD_SOFREE_EXIT`

- `RTEMS_RECORD_SOLISTEN_ENTRY`

- `RTEMS_RECORD_SOLISTEN_EXIT`

- `RTEMS_RECORD_SONEWCONN_ENTRY`

- `RTEMS_RECORD_SONEWCONN_EXIT`

- `RTEMS_RECORD_SORECEIVE_ENTRY`

- `RTEMS_RECORD_SORECEIVE_EXIT`

- `RTEMS_RECORD_SORFLUSH_ENTRY`

- `RTEMS_RECORD_SORFLUSH_EXIT`

- `RTEMS_RECORD_SOSEND_ENTRY`

- `RTEMS_RECORD_SOSEND_EXIT`

- `RTEMS_RECORD_SOSHUTDOWN_ENTRY`

- `RTEMS_RECORD_SOSHUTDOWN_EXIT`

- `RTEMS_RECORD_STATVFS_ENTRY`

- `RTEMS_RECORD_STATVFS_EXIT`

- `RTEMS_RECORD_SYMLINK_ENTRY`

- `RTEMS_RECORD_SYMLINK_EXIT`

- `RTEMS_RECORD_TCP_CLOSE`

- `RTEMS_RECORD_TCP_INPUT`

- `RTEMS_RECORD_TCP_OUTPUT`

- `RTEMS_RECORD_THREAD_BEGIN`

- `RTEMS_RECORD_THREAD_CONTINUE_ENTRY`

- `RTEMS_RECORD_THREAD_CONTINUE_EXIT`

- `RTEMS_RECORD_THREAD_CREATE`

- `RTEMS_RECORD_THREAD_DELETE`

- `RTEMS_RECORD_THREAD_DISPATCH_DISABLE`

- `RTEMS_RECORD_THREAD_DISPATCH_ENABLE`

- `RTEMS_RECORD_THREAD_EXIT`

- `RTEMS_RECORD_THREAD_EXITTED`

- `RTEMS_RECORD_THREAD_PRIO_CURRENT_HIGH`

- `RTEMS_RECORD_THREAD_PRIO_CURRENT_LOW`

- `RTEMS_RECORD_THREAD_PRIO_REAL_HIGH`

- `RTEMS_RECORD_THREAD_PRIO_REAL_LOW`

- `RTEMS_RECORD_THREAD_QUEUE_ADDRESS`

- `RTEMS_RECORD_THREAD_QUEUE_DESTROY`

- `RTEMS_RECORD_THREAD_QUEUE_ENQUEUE`

- `RTEMS_RECORD_THREAD_QUEUE_ENQUEUE_STICKY`

- `RTEMS_RECORD_THREAD_QUEUE_EXTRACT`

- `RTEMS_RECORD_THREAD_QUEUE_ID`

- `RTEMS_RECORD_THREAD_QUEUE_INITIALIZE`

- `RTEMS_RECORD_THREAD_QUEUE_NAME`

- `RTEMS_RECORD_THREAD_QUEUE_SURRENDER`

- `RTEMS_RECORD_THREAD_QUEUE_SURRENDER_STICKY`

- `RTEMS_RECORD_THREAD_RESOURCE_OBTAIN`

- `RTEMS_RECORD_THREAD_RESOURCE_RELEASE`

- `RTEMS_RECORD_THREAD_RESTART`

- `RTEMS_RECORD_THREAD_STACK_CURRENT`

- `RTEMS_RECORD_THREAD_STACK_SIZE`

- `RTEMS_RECORD_THREAD_STACK_USAGE`

- `RTEMS_RECORD_THREAD_START`

- `RTEMS_RECORD_THREAD_STATE_CLEAR`

- `RTEMS_RECORD_THREAD_STATE_SET`

- `RTEMS_RECORD_THREAD_SWITCH_IN`

- `RTEMS_RECORD_THREAD_SWITCH_OUT`

- `RTEMS_RECORD_THREAD_TERMINATE`

- `RTEMS_RECORD_THREAD_TIMER_INSERT_MONOTONIC`

- `RTEMS_RECORD_THREAD_TIMER_INSERT_REALTIME`

- `RTEMS_RECORD_THREAD_TIMER_INSERT_TICKS`

- `RTEMS_RECORD_THREAD_TIMER_REMOVE`

- `RTEMS_RECORD_UDP_INPUT`

- `RTEMS_RECORD_UDP_OUTPUT`

- `RTEMS_RECORD_UMA_ALLOC_PTR`

- `RTEMS_RECORD_UMA_ALLOC_ZONE`

- `RTEMS_RECORD_UMA_FREE_PTR`

- `RTEMS_RECORD_UMA_FREE_ZONE`

- `RTEMS_RECORD_UNLINK_ENTRY`

- `RTEMS_RECORD_UNLINK_EXIT`

- `RTEMS_RECORD_UNMOUNT_ENTRY`

- `RTEMS_RECORD_UNMOUNT_EXIT`

- `RTEMS_RECORD_UPTIME_HIGH`

- `RTEMS_RECORD_UPTIME_LOW`

- `RTEMS_RECORD_WATCHDOG_ADDRESS`

- `RTEMS_RECORD_WATCHDOG_CPU`

- `RTEMS_RECORD_WATCHDOG_INITIALIZE`

- `RTEMS_RECORD_WATCHDOG_INSERT`

- `RTEMS_RECORD_WATCHDOG_PREINITIALIZE`

- `RTEMS_RECORD_WATCHDOG_REMOVE`

- `RTEMS_RECORD_WATCHDOG_ROUTINE`

- `RTEMS_RECORD_WATCHDOG_STATE`

- `RTEMS_RECORD_WORKSPACE_ALLOC_ENTRY`

- `RTEMS_RECORD_WORKSPACE_ALLOC_EXIT`

- `RTEMS_RECORD_WORKSPACE_FREE_ENTY`

- `RTEMS_RECORD_WORKSPACE_FREE_EXIT`

- `RTEMS_RECORD_WORKSPACE_SIZE`

- `RTEMS_RECORD_WORKSPACE_USAGE`

- `RTEMS_RECORD_WRITE_ENTRY`

- `RTEMS_RECORD_WRITE_EXIT`

- `RTEMS_RECORD_WRITEV_ENTRY`

- `RTEMS_RECORD_WRITEV_EXIT`

- `RTEMS_RECORD_SYSTEM_342`

- `RTEMS_RECORD_SYSTEM_343`

- `RTEMS_RECORD_SYSTEM_344`

- `RTEMS_RECORD_SYSTEM_345`

- `RTEMS_RECORD_SYSTEM_346`

- `RTEMS_RECORD_SYSTEM_347`

- `RTEMS_RECORD_SYSTEM_348`

- `RTEMS_RECORD_SYSTEM_349`

- `RTEMS_RECORD_SYSTEM_350`

- `RTEMS_RECORD_SYSTEM_351`

- `RTEMS_RECORD_SYSTEM_352`

- `RTEMS_RECORD_SYSTEM_353`

- `RTEMS_RECORD_SYSTEM_354`

- `RTEMS_RECORD_SYSTEM_355`

- `RTEMS_RECORD_SYSTEM_356`

- `RTEMS_RECORD_SYSTEM_357`

- `RTEMS_RECORD_SYSTEM_358`

- `RTEMS_RECORD_SYSTEM_359`

- `RTEMS_RECORD_SYSTEM_360`

- `RTEMS_RECORD_SYSTEM_361`

- `RTEMS_RECORD_SYSTEM_362`

- `RTEMS_RECORD_SYSTEM_363`

- `RTEMS_RECORD_SYSTEM_364`

- `RTEMS_RECORD_SYSTEM_365`

- `RTEMS_RECORD_SYSTEM_366`

- `RTEMS_RECORD_SYSTEM_367`

- `RTEMS_RECORD_SYSTEM_368`

- `RTEMS_RECORD_SYSTEM_369`

- `RTEMS_RECORD_SYSTEM_370`

- `RTEMS_RECORD_SYSTEM_371`

- `RTEMS_RECORD_SYSTEM_372`

- `RTEMS_RECORD_SYSTEM_373`

- `RTEMS_RECORD_SYSTEM_374`

- `RTEMS_RECORD_SYSTEM_375`

- `RTEMS_RECORD_SYSTEM_376`

- `RTEMS_RECORD_SYSTEM_377`

- `RTEMS_RECORD_SYSTEM_378`

- `RTEMS_RECORD_SYSTEM_379`

- `RTEMS_RECORD_SYSTEM_380`

- `RTEMS_RECORD_SYSTEM_381`

- `RTEMS_RECORD_SYSTEM_382`

- `RTEMS_RECORD_SYSTEM_383`

- `RTEMS_RECORD_SYSTEM_384`

- `RTEMS_RECORD_SYSTEM_385`

- `RTEMS_RECORD_SYSTEM_386`

- `RTEMS_RECORD_SYSTEM_387`

- `RTEMS_RECORD_SYSTEM_388`

- `RTEMS_RECORD_SYSTEM_389`

- `RTEMS_RECORD_SYSTEM_390`

- `RTEMS_RECORD_SYSTEM_391`

- `RTEMS_RECORD_SYSTEM_392`

- `RTEMS_RECORD_SYSTEM_393`

- `RTEMS_RECORD_SYSTEM_394`

- `RTEMS_RECORD_SYSTEM_395`

- `RTEMS_RECORD_SYSTEM_396`

- `RTEMS_RECORD_SYSTEM_397`

- `RTEMS_RECORD_SYSTEM_398`

- `RTEMS_RECORD_SYSTEM_399`

- `RTEMS_RECORD_SYSTEM_400`

- `RTEMS_RECORD_SYSTEM_401`

- `RTEMS_RECORD_SYSTEM_402`

- `RTEMS_RECORD_SYSTEM_403`

- `RTEMS_RECORD_SYSTEM_404`

- `RTEMS_RECORD_SYSTEM_405`

- `RTEMS_RECORD_SYSTEM_406`

- `RTEMS_RECORD_SYSTEM_407`

- `RTEMS_RECORD_SYSTEM_408`

- `RTEMS_RECORD_SYSTEM_409`

- `RTEMS_RECORD_SYSTEM_410`

- `RTEMS_RECORD_SYSTEM_411`

- `RTEMS_RECORD_SYSTEM_412`

- `RTEMS_RECORD_SYSTEM_413`

- `RTEMS_RECORD_SYSTEM_414`

- `RTEMS_RECORD_SYSTEM_415`

- `RTEMS_RECORD_SYSTEM_416`

- `RTEMS_RECORD_SYSTEM_417`

- `RTEMS_RECORD_SYSTEM_418`

- `RTEMS_RECORD_SYSTEM_419`

- `RTEMS_RECORD_SYSTEM_420`

- `RTEMS_RECORD_SYSTEM_421`

- `RTEMS_RECORD_SYSTEM_422`

- `RTEMS_RECORD_SYSTEM_423`

- `RTEMS_RECORD_SYSTEM_424`

- `RTEMS_RECORD_SYSTEM_425`

- `RTEMS_RECORD_SYSTEM_426`

- `RTEMS_RECORD_SYSTEM_427`

- `RTEMS_RECORD_SYSTEM_428`

- `RTEMS_RECORD_SYSTEM_429`

- `RTEMS_RECORD_SYSTEM_430`

- `RTEMS_RECORD_SYSTEM_431`

- `RTEMS_RECORD_SYSTEM_432`

- `RTEMS_RECORD_SYSTEM_433`

- `RTEMS_RECORD_SYSTEM_434`

- `RTEMS_RECORD_SYSTEM_435`

- `RTEMS_RECORD_SYSTEM_436`

- `RTEMS_RECORD_SYSTEM_437`

- `RTEMS_RECORD_SYSTEM_438`

- `RTEMS_RECORD_SYSTEM_439`

- `RTEMS_RECORD_SYSTEM_440`

- `RTEMS_RECORD_SYSTEM_441`

- `RTEMS_RECORD_SYSTEM_442`

- `RTEMS_RECORD_SYSTEM_443`

- `RTEMS_RECORD_SYSTEM_444`

- `RTEMS_RECORD_SYSTEM_445`

- `RTEMS_RECORD_SYSTEM_446`

- `RTEMS_RECORD_SYSTEM_447`

- `RTEMS_RECORD_SYSTEM_448`

- `RTEMS_RECORD_SYSTEM_449`

- `RTEMS_RECORD_SYSTEM_450`

- `RTEMS_RECORD_SYSTEM_451`

- `RTEMS_RECORD_SYSTEM_452`

- `RTEMS_RECORD_SYSTEM_453`

- `RTEMS_RECORD_SYSTEM_454`

- `RTEMS_RECORD_SYSTEM_455`

- `RTEMS_RECORD_SYSTEM_456`

- `RTEMS_RECORD_SYSTEM_457`

- `RTEMS_RECORD_SYSTEM_458`

- `RTEMS_RECORD_SYSTEM_459`

- `RTEMS_RECORD_SYSTEM_460`

- `RTEMS_RECORD_SYSTEM_461`

- `RTEMS_RECORD_SYSTEM_462`

- `RTEMS_RECORD_SYSTEM_463`

- `RTEMS_RECORD_SYSTEM_464`

- `RTEMS_RECORD_SYSTEM_465`

- `RTEMS_RECORD_SYSTEM_466`

- `RTEMS_RECORD_SYSTEM_467`

- `RTEMS_RECORD_SYSTEM_468`

- `RTEMS_RECORD_SYSTEM_469`

- `RTEMS_RECORD_SYSTEM_470`

- `RTEMS_RECORD_SYSTEM_471`

- `RTEMS_RECORD_SYSTEM_472`

- `RTEMS_RECORD_SYSTEM_473`

- `RTEMS_RECORD_SYSTEM_474`

- `RTEMS_RECORD_SYSTEM_475`

- `RTEMS_RECORD_SYSTEM_476`

- `RTEMS_RECORD_SYSTEM_477`

- `RTEMS_RECORD_SYSTEM_478`

- `RTEMS_RECORD_SYSTEM_479`

- `RTEMS_RECORD_SYSTEM_480`

- `RTEMS_RECORD_SYSTEM_481`

- `RTEMS_RECORD_SYSTEM_482`

- `RTEMS_RECORD_SYSTEM_483`

- `RTEMS_RECORD_SYSTEM_484`

- `RTEMS_RECORD_SYSTEM_485`

- `RTEMS_RECORD_SYSTEM_486`

- `RTEMS_RECORD_SYSTEM_487`

- `RTEMS_RECORD_SYSTEM_488`

- `RTEMS_RECORD_SYSTEM_489`

- `RTEMS_RECORD_SYSTEM_490`

- `RTEMS_RECORD_SYSTEM_491`

- `RTEMS_RECORD_SYSTEM_492`

- `RTEMS_RECORD_SYSTEM_493`

- `RTEMS_RECORD_SYSTEM_494`

- `RTEMS_RECORD_SYSTEM_495`

- `RTEMS_RECORD_SYSTEM_496`

- `RTEMS_RECORD_SYSTEM_497`

- `RTEMS_RECORD_SYSTEM_498`

- `RTEMS_RECORD_SYSTEM_499`

- `RTEMS_RECORD_SYSTEM_500`

- `RTEMS_RECORD_SYSTEM_501`

- `RTEMS_RECORD_SYSTEM_502`

- `RTEMS_RECORD_SYSTEM_503`

- `RTEMS_RECORD_SYSTEM_504`

- `RTEMS_RECORD_SYSTEM_505`

- `RTEMS_RECORD_SYSTEM_506`

- `RTEMS_RECORD_SYSTEM_507`

- `RTEMS_RECORD_SYSTEM_508`

- `RTEMS_RECORD_SYSTEM_509`

- `RTEMS_RECORD_SYSTEM_510`

- `RTEMS_RECORD_SYSTEM_511`

- `RTEMS_RECORD_USER_0`

- `RTEMS_RECORD_USER_1`

- `RTEMS_RECORD_USER_2`

- `RTEMS_RECORD_USER_3`

- `RTEMS_RECORD_USER_4`

- `RTEMS_RECORD_USER_5`

- `RTEMS_RECORD_USER_6`

- `RTEMS_RECORD_USER_7`

- `RTEMS_RECORD_USER_8`

- `RTEMS_RECORD_USER_9`

- `RTEMS_RECORD_USER_10`

- `RTEMS_RECORD_USER_11`

- `RTEMS_RECORD_USER_12`

- `RTEMS_RECORD_USER_13`

- `RTEMS_RECORD_USER_14`

- `RTEMS_RECORD_USER_15`

- `RTEMS_RECORD_USER_16`

- `RTEMS_RECORD_USER_17`

- `RTEMS_RECORD_USER_18`

- `RTEMS_RECORD_USER_19`

- `RTEMS_RECORD_USER_20`

- `RTEMS_RECORD_USER_21`

- `RTEMS_RECORD_USER_22`

- `RTEMS_RECORD_USER_23`

- `RTEMS_RECORD_USER_24`

- `RTEMS_RECORD_USER_25`

- `RTEMS_RECORD_USER_26`

- `RTEMS_RECORD_USER_27`

- `RTEMS_RECORD_USER_28`

- `RTEMS_RECORD_USER_29`

- `RTEMS_RECORD_USER_30`

- `RTEMS_RECORD_USER_31`

- `RTEMS_RECORD_USER_32`

- `RTEMS_RECORD_USER_33`

- `RTEMS_RECORD_USER_34`

- `RTEMS_RECORD_USER_35`

- `RTEMS_RECORD_USER_36`

- `RTEMS_RECORD_USER_37`

- `RTEMS_RECORD_USER_38`

- `RTEMS_RECORD_USER_39`

- `RTEMS_RECORD_USER_40`

- `RTEMS_RECORD_USER_41`

- `RTEMS_RECORD_USER_42`

- `RTEMS_RECORD_USER_43`

- `RTEMS_RECORD_USER_44`

- `RTEMS_RECORD_USER_45`

- `RTEMS_RECORD_USER_46`

- `RTEMS_RECORD_USER_47`

- `RTEMS_RECORD_USER_48`

- `RTEMS_RECORD_USER_49`

- `RTEMS_RECORD_USER_50`

- `RTEMS_RECORD_USER_51`

- `RTEMS_RECORD_USER_52`

- `RTEMS_RECORD_USER_53`

- `RTEMS_RECORD_USER_54`

- `RTEMS_RECORD_USER_55`

- `RTEMS_RECORD_USER_56`

- `RTEMS_RECORD_USER_57`

- `RTEMS_RECORD_USER_58`

- `RTEMS_RECORD_USER_59`

- `RTEMS_RECORD_USER_60`

- `RTEMS_RECORD_USER_61`

- `RTEMS_RECORD_USER_62`

- `RTEMS_RECORD_USER_63`

- `RTEMS_RECORD_USER_64`

- `RTEMS_RECORD_USER_65`

- `RTEMS_RECORD_USER_66`

- `RTEMS_RECORD_USER_67`

- `RTEMS_RECORD_USER_68`

- `RTEMS_RECORD_USER_69`

- `RTEMS_RECORD_USER_70`

- `RTEMS_RECORD_USER_71`

- `RTEMS_RECORD_USER_72`

- `RTEMS_RECORD_USER_73`

- `RTEMS_RECORD_USER_74`

- `RTEMS_RECORD_USER_75`

- `RTEMS_RECORD_USER_76`

- `RTEMS_RECORD_USER_77`

- `RTEMS_RECORD_USER_78`

- `RTEMS_RECORD_USER_79`

- `RTEMS_RECORD_USER_80`

- `RTEMS_RECORD_USER_81`

- `RTEMS_RECORD_USER_82`

- `RTEMS_RECORD_USER_83`

- `RTEMS_RECORD_USER_84`

- `RTEMS_RECORD_USER_85`

- `RTEMS_RECORD_USER_86`

- `RTEMS_RECORD_USER_87`

- `RTEMS_RECORD_USER_88`

- `RTEMS_RECORD_USER_89`

- `RTEMS_RECORD_USER_90`

- `RTEMS_RECORD_USER_91`

- `RTEMS_RECORD_USER_92`

- `RTEMS_RECORD_USER_93`

- `RTEMS_RECORD_USER_94`

- `RTEMS_RECORD_USER_95`

- `RTEMS_RECORD_USER_96`

- `RTEMS_RECORD_USER_97`

- `RTEMS_RECORD_USER_98`

- `RTEMS_RECORD_USER_99`

- `RTEMS_RECORD_USER_100`

- `RTEMS_RECORD_USER_101`

- `RTEMS_RECORD_USER_102`

- `RTEMS_RECORD_USER_103`

- `RTEMS_RECORD_USER_104`

- `RTEMS_RECORD_USER_105`

- `RTEMS_RECORD_USER_106`

- `RTEMS_RECORD_USER_107`

- `RTEMS_RECORD_USER_108`

- `RTEMS_RECORD_USER_109`

- `RTEMS_RECORD_USER_110`

- `RTEMS_RECORD_USER_111`

- `RTEMS_RECORD_USER_112`

- `RTEMS_RECORD_USER_113`

- `RTEMS_RECORD_USER_114`

- `RTEMS_RECORD_USER_115`

- `RTEMS_RECORD_USER_116`

- `RTEMS_RECORD_USER_117`

- `RTEMS_RECORD_USER_118`

- `RTEMS_RECORD_USER_119`

- `RTEMS_RECORD_USER_120`

- `RTEMS_RECORD_USER_121`

- `RTEMS_RECORD_USER_122`

- `RTEMS_RECORD_USER_123`

- `RTEMS_RECORD_USER_124`

- `RTEMS_RECORD_USER_125`

- `RTEMS_RECORD_USER_126`

- `RTEMS_RECORD_USER_127`

- `RTEMS_RECORD_USER_128`

- `RTEMS_RECORD_USER_129`

- `RTEMS_RECORD_USER_130`

- `RTEMS_RECORD_USER_131`

- `RTEMS_RECORD_USER_132`

- `RTEMS_RECORD_USER_133`

- `RTEMS_RECORD_USER_134`

- `RTEMS_RECORD_USER_135`

- `RTEMS_RECORD_USER_136`

- `RTEMS_RECORD_USER_137`

- `RTEMS_RECORD_USER_138`

- `RTEMS_RECORD_USER_139`

- `RTEMS_RECORD_USER_140`

- `RTEMS_RECORD_USER_141`

- `RTEMS_RECORD_USER_142`

- `RTEMS_RECORD_USER_143`

- `RTEMS_RECORD_USER_144`

- `RTEMS_RECORD_USER_145`

- `RTEMS_RECORD_USER_146`

- `RTEMS_RECORD_USER_147`

- `RTEMS_RECORD_USER_148`

- `RTEMS_RECORD_USER_149`

- `RTEMS_RECORD_USER_150`

- `RTEMS_RECORD_USER_151`

- `RTEMS_RECORD_USER_152`

- `RTEMS_RECORD_USER_153`

- `RTEMS_RECORD_USER_154`

- `RTEMS_RECORD_USER_155`

- `RTEMS_RECORD_USER_156`

- `RTEMS_RECORD_USER_157`

- `RTEMS_RECORD_USER_158`

- `RTEMS_RECORD_USER_159`

- `RTEMS_RECORD_USER_160`

- `RTEMS_RECORD_USER_161`

- `RTEMS_RECORD_USER_162`

- `RTEMS_RECORD_USER_163`

- `RTEMS_RECORD_USER_164`

- `RTEMS_RECORD_USER_165`

- `RTEMS_RECORD_USER_166`

- `RTEMS_RECORD_USER_167`

- `RTEMS_RECORD_USER_168`

- `RTEMS_RECORD_USER_169`

- `RTEMS_RECORD_USER_170`

- `RTEMS_RECORD_USER_171`

- `RTEMS_RECORD_USER_172`

- `RTEMS_RECORD_USER_173`

- `RTEMS_RECORD_USER_174`

- `RTEMS_RECORD_USER_175`

- `RTEMS_RECORD_USER_176`

- `RTEMS_RECORD_USER_177`

- `RTEMS_RECORD_USER_178`

- `RTEMS_RECORD_USER_179`

- `RTEMS_RECORD_USER_180`

- `RTEMS_RECORD_USER_181`

- `RTEMS_RECORD_USER_182`

- `RTEMS_RECORD_USER_183`

- `RTEMS_RECORD_USER_184`

- `RTEMS_RECORD_USER_185`

- `RTEMS_RECORD_USER_186`

- `RTEMS_RECORD_USER_187`

- `RTEMS_RECORD_USER_188`

- `RTEMS_RECORD_USER_189`

- `RTEMS_RECORD_USER_190`

- `RTEMS_RECORD_USER_191`

- `RTEMS_RECORD_USER_192`

- `RTEMS_RECORD_USER_193`

- `RTEMS_RECORD_USER_194`

- `RTEMS_RECORD_USER_195`

- `RTEMS_RECORD_USER_196`

- `RTEMS_RECORD_USER_197`

- `RTEMS_RECORD_USER_198`

- `RTEMS_RECORD_USER_199`

- `RTEMS_RECORD_USER_200`

- `RTEMS_RECORD_USER_201`

- `RTEMS_RECORD_USER_202`

- `RTEMS_RECORD_USER_203`

- `RTEMS_RECORD_USER_204`

- `RTEMS_RECORD_USER_205`

- `RTEMS_RECORD_USER_206`

- `RTEMS_RECORD_USER_207`

- `RTEMS_RECORD_USER_208`

- `RTEMS_RECORD_USER_209`

- `RTEMS_RECORD_USER_210`

- `RTEMS_RECORD_USER_211`

- `RTEMS_RECORD_USER_212`

- `RTEMS_RECORD_USER_213`

- `RTEMS_RECORD_USER_214`

- `RTEMS_RECORD_USER_215`

- `RTEMS_RECORD_USER_216`

- `RTEMS_RECORD_USER_217`

- `RTEMS_RECORD_USER_218`

- `RTEMS_RECORD_USER_219`

- `RTEMS_RECORD_USER_220`

- `RTEMS_RECORD_USER_221`

- `RTEMS_RECORD_USER_222`

- `RTEMS_RECORD_USER_223`

- `RTEMS_RECORD_USER_224`

- `RTEMS_RECORD_USER_225`

- `RTEMS_RECORD_USER_226`

- `RTEMS_RECORD_USER_227`

- `RTEMS_RECORD_USER_228`

- `RTEMS_RECORD_USER_229`

- `RTEMS_RECORD_USER_230`

- `RTEMS_RECORD_USER_231`

- `RTEMS_RECORD_USER_232`

- `RTEMS_RECORD_USER_233`

- `RTEMS_RECORD_USER_234`

- `RTEMS_RECORD_USER_235`

- `RTEMS_RECORD_USER_236`

- `RTEMS_RECORD_USER_237`

- `RTEMS_RECORD_USER_238`

- `RTEMS_RECORD_USER_239`

- `RTEMS_RECORD_USER_240`

- `RTEMS_RECORD_USER_241`

- `RTEMS_RECORD_USER_242`

- `RTEMS_RECORD_USER_243`

- `RTEMS_RECORD_USER_244`

- `RTEMS_RECORD_USER_245`

- `RTEMS_RECORD_USER_246`

- `RTEMS_RECORD_USER_247`

- `RTEMS_RECORD_USER_248`

- `RTEMS_RECORD_USER_249`

- `RTEMS_RECORD_USER_250`

- `RTEMS_RECORD_USER_251`

- `RTEMS_RECORD_USER_252`

- `RTEMS_RECORD_USER_253`

- `RTEMS_RECORD_USER_254`

- `RTEMS_RECORD_USER_255`

- `RTEMS_RECORD_USER_256`

- `RTEMS_RECORD_USER_257`

- `RTEMS_RECORD_USER_258`

- `RTEMS_RECORD_USER_259`

- `RTEMS_RECORD_USER_260`

- `RTEMS_RECORD_USER_261`

- `RTEMS_RECORD_USER_262`

- `RTEMS_RECORD_USER_263`

- `RTEMS_RECORD_USER_264`

- `RTEMS_RECORD_USER_265`

- `RTEMS_RECORD_USER_266`

- `RTEMS_RECORD_USER_267`

- `RTEMS_RECORD_USER_268`

- `RTEMS_RECORD_USER_269`

- `RTEMS_RECORD_USER_270`

- `RTEMS_RECORD_USER_271`

- `RTEMS_RECORD_USER_272`

- `RTEMS_RECORD_USER_273`

- `RTEMS_RECORD_USER_274`

- `RTEMS_RECORD_USER_275`

- `RTEMS_RECORD_USER_276`

- `RTEMS_RECORD_USER_277`

- `RTEMS_RECORD_USER_278`

- `RTEMS_RECORD_USER_279`

- `RTEMS_RECORD_USER_280`

- `RTEMS_RECORD_USER_281`

- `RTEMS_RECORD_USER_282`

- `RTEMS_RECORD_USER_283`

- `RTEMS_RECORD_USER_284`

- `RTEMS_RECORD_USER_285`

- `RTEMS_RECORD_USER_286`

- `RTEMS_RECORD_USER_287`

- `RTEMS_RECORD_USER_288`

- `RTEMS_RECORD_USER_289`

- `RTEMS_RECORD_USER_290`

- `RTEMS_RECORD_USER_291`

- `RTEMS_RECORD_USER_292`

- `RTEMS_RECORD_USER_293`

- `RTEMS_RECORD_USER_294`

- `RTEMS_RECORD_USER_295`

- `RTEMS_RECORD_USER_296`

- `RTEMS_RECORD_USER_297`

- `RTEMS_RECORD_USER_298`

- `RTEMS_RECORD_USER_299`

- `RTEMS_RECORD_USER_300`

- `RTEMS_RECORD_USER_301`

- `RTEMS_RECORD_USER_302`

- `RTEMS_RECORD_USER_303`

- `RTEMS_RECORD_USER_304`

- `RTEMS_RECORD_USER_305`

- `RTEMS_RECORD_USER_306`

- `RTEMS_RECORD_USER_307`

- `RTEMS_RECORD_USER_308`

- `RTEMS_RECORD_USER_309`

- `RTEMS_RECORD_USER_310`

- `RTEMS_RECORD_USER_311`

- `RTEMS_RECORD_USER_312`

- `RTEMS_RECORD_USER_313`

- `RTEMS_RECORD_USER_314`

- `RTEMS_RECORD_USER_315`

- `RTEMS_RECORD_USER_316`

- `RTEMS_RECORD_USER_317`

- `RTEMS_RECORD_USER_318`

- `RTEMS_RECORD_USER_319`

- `RTEMS_RECORD_USER_320`

- `RTEMS_RECORD_USER_321`

- `RTEMS_RECORD_USER_322`

- `RTEMS_RECORD_USER_323`

- `RTEMS_RECORD_USER_324`

- `RTEMS_RECORD_USER_325`

- `RTEMS_RECORD_USER_326`

- `RTEMS_RECORD_USER_327`

- `RTEMS_RECORD_USER_328`

- `RTEMS_RECORD_USER_329`

- `RTEMS_RECORD_USER_330`

- `RTEMS_RECORD_USER_331`

- `RTEMS_RECORD_USER_332`

- `RTEMS_RECORD_USER_333`

- `RTEMS_RECORD_USER_334`

- `RTEMS_RECORD_USER_335`

- `RTEMS_RECORD_USER_336`

- `RTEMS_RECORD_USER_337`

- `RTEMS_RECORD_USER_338`

- `RTEMS_RECORD_USER_339`

- `RTEMS_RECORD_USER_340`

- `RTEMS_RECORD_USER_341`

- `RTEMS_RECORD_USER_342`

- `RTEMS_RECORD_USER_343`

- `RTEMS_RECORD_USER_344`

- `RTEMS_RECORD_USER_345`

- `RTEMS_RECORD_USER_346`

- `RTEMS_RECORD_USER_347`

- `RTEMS_RECORD_USER_348`

- `RTEMS_RECORD_USER_349`

- `RTEMS_RECORD_USER_350`

- `RTEMS_RECORD_USER_351`

- `RTEMS_RECORD_USER_352`

- `RTEMS_RECORD_USER_353`

- `RTEMS_RECORD_USER_354`

- `RTEMS_RECORD_USER_355`

- `RTEMS_RECORD_USER_356`

- `RTEMS_RECORD_USER_357`

- `RTEMS_RECORD_USER_358`

- `RTEMS_RECORD_USER_359`

- `RTEMS_RECORD_USER_360`

- `RTEMS_RECORD_USER_361`

- `RTEMS_RECORD_USER_362`

- `RTEMS_RECORD_USER_363`

- `RTEMS_RECORD_USER_364`

- `RTEMS_RECORD_USER_365`

- `RTEMS_RECORD_USER_366`

- `RTEMS_RECORD_USER_367`

- `RTEMS_RECORD_USER_368`

- `RTEMS_RECORD_USER_369`

- `RTEMS_RECORD_USER_370`

- `RTEMS_RECORD_USER_371`

- `RTEMS_RECORD_USER_372`

- `RTEMS_RECORD_USER_373`

- `RTEMS_RECORD_USER_374`

- `RTEMS_RECORD_USER_375`

- `RTEMS_RECORD_USER_376`

- `RTEMS_RECORD_USER_377`

- `RTEMS_RECORD_USER_378`

- `RTEMS_RECORD_USER_379`

- `RTEMS_RECORD_USER_380`

- `RTEMS_RECORD_USER_381`

- `RTEMS_RECORD_USER_382`

- `RTEMS_RECORD_USER_383`

- `RTEMS_RECORD_USER_384`

- `RTEMS_RECORD_USER_385`

- `RTEMS_RECORD_USER_386`

- `RTEMS_RECORD_USER_387`

- `RTEMS_RECORD_USER_388`

- `RTEMS_RECORD_USER_389`

- `RTEMS_RECORD_USER_390`

- `RTEMS_RECORD_USER_391`

- `RTEMS_RECORD_USER_392`

- `RTEMS_RECORD_USER_393`

- `RTEMS_RECORD_USER_394`

- `RTEMS_RECORD_USER_395`

- `RTEMS_RECORD_USER_396`

- `RTEMS_RECORD_USER_397`

- `RTEMS_RECORD_USER_398`

- `RTEMS_RECORD_USER_399`

- `RTEMS_RECORD_USER_400`

- `RTEMS_RECORD_USER_401`

- `RTEMS_RECORD_USER_402`

- `RTEMS_RECORD_USER_403`

- `RTEMS_RECORD_USER_404`

- `RTEMS_RECORD_USER_405`

- `RTEMS_RECORD_USER_406`

- `RTEMS_RECORD_USER_407`

- `RTEMS_RECORD_USER_408`

- `RTEMS_RECORD_USER_409`

- `RTEMS_RECORD_USER_410`

- `RTEMS_RECORD_USER_411`

- `RTEMS_RECORD_USER_412`

- `RTEMS_RECORD_USER_413`

- `RTEMS_RECORD_USER_414`

- `RTEMS_RECORD_USER_415`

- `RTEMS_RECORD_USER_416`

- `RTEMS_RECORD_USER_417`

- `RTEMS_RECORD_USER_418`

- `RTEMS_RECORD_USER_419`

- `RTEMS_RECORD_USER_420`

- `RTEMS_RECORD_USER_421`

- `RTEMS_RECORD_USER_422`

- `RTEMS_RECORD_USER_423`

- `RTEMS_RECORD_USER_424`

- `RTEMS_RECORD_USER_425`

- `RTEMS_RECORD_USER_426`

- `RTEMS_RECORD_USER_427`

- `RTEMS_RECORD_USER_428`

- `RTEMS_RECORD_USER_429`

- `RTEMS_RECORD_USER_430`

- `RTEMS_RECORD_USER_431`

- `RTEMS_RECORD_USER_432`

- `RTEMS_RECORD_USER_433`

- `RTEMS_RECORD_USER_434`

- `RTEMS_RECORD_USER_435`

- `RTEMS_RECORD_USER_436`

- `RTEMS_RECORD_USER_437`

- `RTEMS_RECORD_USER_438`

- `RTEMS_RECORD_USER_439`

- `RTEMS_RECORD_USER_440`

- `RTEMS_RECORD_USER_441`

- `RTEMS_RECORD_USER_442`

- `RTEMS_RECORD_USER_443`

- `RTEMS_RECORD_USER_444`

- `RTEMS_RECORD_USER_445`

- `RTEMS_RECORD_USER_446`

- `RTEMS_RECORD_USER_447`

- `RTEMS_RECORD_USER_448`

- `RTEMS_RECORD_USER_449`

- `RTEMS_RECORD_USER_450`

- `RTEMS_RECORD_USER_451`

- `RTEMS_RECORD_USER_452`

- `RTEMS_RECORD_USER_453`

- `RTEMS_RECORD_USER_454`

- `RTEMS_RECORD_USER_455`

- `RTEMS_RECORD_USER_456`

- `RTEMS_RECORD_USER_457`

- `RTEMS_RECORD_USER_458`

- `RTEMS_RECORD_USER_459`

- `RTEMS_RECORD_USER_460`

- `RTEMS_RECORD_USER_461`

- `RTEMS_RECORD_USER_462`

- `RTEMS_RECORD_USER_463`

- `RTEMS_RECORD_USER_464`

- `RTEMS_RECORD_USER_465`

- `RTEMS_RECORD_USER_466`

- `RTEMS_RECORD_USER_467`

- `RTEMS_RECORD_USER_468`

- `RTEMS_RECORD_USER_469`

- `RTEMS_RECORD_USER_470`

- `RTEMS_RECORD_USER_471`

- `RTEMS_RECORD_USER_472`

- `RTEMS_RECORD_USER_473`

- `RTEMS_RECORD_USER_474`

- `RTEMS_RECORD_USER_475`

- `RTEMS_RECORD_USER_476`

- `RTEMS_RECORD_USER_477`

- `RTEMS_RECORD_USER_478`

- `RTEMS_RECORD_USER_479`

- `RTEMS_RECORD_USER_480`

- `RTEMS_RECORD_USER_481`

- `RTEMS_RECORD_USER_482`

- `RTEMS_RECORD_USER_483`

- `RTEMS_RECORD_USER_484`

- `RTEMS_RECORD_USER_485`

- `RTEMS_RECORD_USER_486`

- `RTEMS_RECORD_USER_487`

- `RTEMS_RECORD_USER_488`

- `RTEMS_RECORD_USER_489`

- `RTEMS_RECORD_USER_490`

- `RTEMS_RECORD_USER_491`

- `RTEMS_RECORD_USER_492`

- `RTEMS_RECORD_USER_493`

- `RTEMS_RECORD_USER_494`

- `RTEMS_RECORD_USER_495`

- `RTEMS_RECORD_USER_496`

- `RTEMS_RECORD_USER_497`

- `RTEMS_RECORD_USER_498`

- `RTEMS_RECORD_USER_499`

- `RTEMS_RECORD_USER_500`

- `RTEMS_RECORD_USER_501`

- `RTEMS_RECORD_USER_502`

- `RTEMS_RECORD_USER_503`

- `RTEMS_RECORD_USER_504`

- `RTEMS_RECORD_USER_505`

- `RTEMS_RECORD_USER_506`

- `RTEMS_RECORD_USER_507`

- `RTEMS_RECORD_USER_508`

- `RTEMS_RECORD_USER_509`

- `RTEMS_RECORD_USER_510`

- `RTEMS_RECORD_USER_511`

```{eval-rst}
.. rubric:: DESCRIPTION:
```

The system owns the events from {c:macro}`RTEMS_RECORD_EMPTY` up to and
including {c:macro}`RTEMS_RECORD_SYSTEM_511`. The application owns the events
from {c:macro}`RTEMS_RECORD_USER_0` up to and including
{c:macro}`RTEMS_RECORD_USER_511`.

% Generated from spec:/rtems/record/if/fetch-control

```{index} rtems_record_fetch_control
```

(InterfaceRtemsRecordFetchControl)=

### rtems_record_fetch_control

This structure controls the record fetches of {c:func}`rtems_record_fetch`.

```{eval-rst}
.. rubric:: MEMBERS:
```

fetched_items
: This member references the first item which the last call of
  {c:func}`rtems_record_fetch` fetched.

fetched_count
: This member contains the count of items which the last call of
  {c:func}`rtems_record_fetch` fetched.

internal
: This member contains the state of the record fetches. Only
  {c:func}`rtems_record_fetch_initialize` and {c:func}`rtems_record_fetch`
  shall access the members.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

{c:func}`rtems_record_fetch_initialize` shall initialize the structure.

% Generated from spec:/rtems/record/if/fetch-status

```{index} rtems_record_fetch_status
```

(InterfaceRtemsRecordFetchStatus)=

### rtems_record_fetch_status

This enumeration defines the status codes which {c:func}`rtems_record_fetch`
returns.

```{eval-rst}
.. rubric:: ENUMERATORS:
```

RTEMS_RECORD_FETCH_DONE
: This status indicates that the current round of record fetches for all
  configured processors is done.

RTEMS_RECORD_FETCH_CONTINUE
: This status indicates that the current round of record fetches for all
  configured processors has to continue.

RTEMS_RECORD_FETCH_INVALID_ITEM_COUNT
: This status indicates that the item count of the fetch control is invalid.

% Generated from spec:/rtems/record/if/item

```{index} rtems_record_item
```

(InterfaceRtemsRecordItem)=

### rtems_record_item

This structure represents a record item in the native format.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

The event member contains the time event. The data member contains the event
data.

```{eval-rst}
.. rubric:: NOTES:
```

The structure is packed.

% Generated from spec:/rtems/record/if/item-32

```{index} rtems_record_item_32
```

(InterfaceRtemsRecordItem32)=

### rtems_record_item_32

This structure represents a record item in the 32-bit format.

```{eval-rst}
.. rubric:: MEMBERS:
```

event
: This member contains the time event.

data
: This member contains the event data.

% Generated from spec:/rtems/record/if/item-64

```{index} rtems_record_item_64
```

(InterfaceRtemsRecordItem64)=

### rtems_record_item_64

This structure represents a record item in the 64-bit format.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

The event member contains the time event. The data member contains the event
data.

```{eval-rst}
.. rubric:: NOTES:
```

The structure is packed.

% Generated from spec:/rtems/signal/if/set

```{index} rtems_signal_set
```

(InterfaceRtemsSignalSet)=

### rtems_signal_set

This integer type represents a bit field which can hold exactly 32 individual
signals.

% Generated from spec:/rtems/config/if/stack-allocate-hook

```{index} rtems_stack_allocate_hook
```

(InterfaceRtemsStackAllocateHook)=

### rtems_stack_allocate_hook

A thread stack allocator allocate handler shall have this type.

% Generated from spec:/rtems/config/if/stack-allocate-init-hook

```{index} rtems_stack_allocate_init_hook
```

(InterfaceRtemsStackAllocateInitHook)=

### rtems_stack_allocate_init_hook

A task stack allocator initialization handler shall have this type.

% Generated from spec:/rtems/stackchk/if/info

```{index} rtems_stack_checker_info
```

(InterfaceRtemsStackCheckerInfo)=

### rtems_stack_checker_info

This structure provides the information of a stack.

```{eval-rst}
.. rubric:: MEMBERS:
```

id
: This member contains the object identifier of the thread which uses the
  stack. For an interrupt stack, the member contains the processor index.

name
: This member references the name of the object which uses the stack. For a
  thread, the member references the first 21 characters of the name of the
  thread, or the whole name if it is shorter. For an interrupt stack, the
  member references the string "Interrupt Stack".

begin
: This member references the begin of the {term}`allocated stack area` without
  the {term}`stack checker pattern area`.

size
: This member contains the size in bytes of the {term}`allocated stack area`
  without the {term}`stack checker pattern area`.

current
: This member references the {term}`stack pointer` of the stack. For a thread,
  the member contains the stack pointer of the saved thread context. For an
  interrupt stack, the member is
  [NULL](https://en.cppreference.com/w/c/types/NULL).

used
: This member contains the maximum size in bytes which the
  {term}`used stack area` reached. The stack checker fills the stack with a
  fill pattern when it sets up the stack. The member is the distance in bytes
  from the begin of the {term}`used stack area` to the deepest word without the
  fill pattern. The deepest word is the word farthest from this begin in the
  direction of stack growth. In case the stack checker is not initialized, the
  member is [UINTPTR_MAX](https://en.cppreference.com/w/c/types/integer).

% Generated from spec:/rtems/stackchk/if/visitor

```{index} rtems_stack_checker_visitor
```

(InterfaceRtemsStackCheckerVisitor)=

### rtems_stack_checker_visitor

Visitor routines invoked by {c:func}`rtems_stack_checker_iterate` shall have
this type.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

The first parameter is the stack information. The second parameter is the
argument passed to {c:func}`rtems_stack_checker_iterate`. The stack information
and the name which it references are valid only while the visitor routine runs.

% Generated from spec:/rtems/config/if/stack-free-hook

```{index} rtems_stack_free_hook
```

(InterfaceRtemsStackFreeHook)=

### rtems_stack_free_hook

A task stack allocator free handler shall have this type.

% Generated from spec:/rtems/status/if/code

```{index} rtems_status_code
```

(InterfaceRtemsStatusCode)=

### rtems_status_code

This enumeration provides status codes for directives of the Classic API.

```{eval-rst}
.. rubric:: ENUMERATORS:
```

RTEMS_SUCCESSFUL
: This status code indicates successful completion of a requested operation.

RTEMS_TASK_EXITTED
: This status code indicates that a thread exitted.

RTEMS_MP_NOT_CONFIGURED
: This status code indicates that multiprocessing was not configured.

RTEMS_INVALID_NAME
: This status code indicates that an object name was invalid.

RTEMS_INVALID_ID
: This status code indicates that an object identifier was invalid.

RTEMS_TOO_MANY
: This status code indicates you have attempted to create too many instances of
  a particular object class.

RTEMS_TIMEOUT
: This status code indicates that a blocking directive timed out.

RTEMS_OBJECT_WAS_DELETED
: This status code indicates the object was deleted while the thread was
  blocked waiting.

RTEMS_INVALID_SIZE
: This status code indicates that a specified size was invalid.

RTEMS_INVALID_ADDRESS
: This status code indicates that a specified address was invalid.

RTEMS_INVALID_NUMBER
: This status code indicates that a specified number was invalid.

RTEMS_NOT_DEFINED
: This status code indicates that the item has not been initialized.

RTEMS_RESOURCE_IN_USE
: This status code indicates that the object still had resources in use.

RTEMS_UNSATISFIED
: This status code indicates that the request was not satisfied.

RTEMS_INCORRECT_STATE
: This status code indicates that an object was in wrong state for the
  requested operation.

RTEMS_ALREADY_SUSPENDED
: This status code indicates that the thread was already suspended.

RTEMS_ILLEGAL_ON_SELF
: This status code indicates that the operation was illegal on the calling
  thread.

RTEMS_ILLEGAL_ON_REMOTE_OBJECT
: This status code indicates that the operation was illegal on a remote object.

RTEMS_CALLED_FROM_ISR
: This status code indicates that the operation should not be called from this
  execution environment.

RTEMS_INVALID_PRIORITY
: This status code indicates that an invalid thread priority was provided.

RTEMS_INVALID_CLOCK
: This status code indicates that a specified date or time was invalid.

RTEMS_INVALID_NODE
: This status code indicates that a specified node identifier was invalid.

RTEMS_NOT_CONFIGURED
: This status code indicates that the directive was not configured.

RTEMS_NOT_OWNER_OF_RESOURCE
: This status code indicates that the caller was not the owner of the resource.

RTEMS_NOT_IMPLEMENTED
: This status code indicates the directive or requested portion of the
  directive is not implemented. This is a hint that you have stumbled across an
  opportunity to submit code to the RTEMS Project.

RTEMS_INTERNAL_ERROR
: This status code indicates that an internal RTEMS inconsistency was detected.

RTEMS_NO_MEMORY
: This status code indicates that the directive attempted to allocate memory
  but was unable to do so.

RTEMS_IO_ERROR
: This status code indicates a device driver IO error.

RTEMS_INTERRUPTED
: This status code is used internally by the implementation to indicate a
  blocking device driver call has been interrupted and should be reflected to
  the caller as interrupted.

RTEMS_PROXY_BLOCKING
: This status code is used internally by the implementation when performing
  operations on behalf of remote tasks. This is referred to as proxying
  operations and this status indicates that the operation could not be
  completed immediately and the proxy is blocking.

% Generated from spec:/rtems/task/if/task

```{index} rtems_task
```

(InterfaceRtemsTask)=

### rtems_task

This type defines the return type of task entry points.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

This type can be used to document task entry points in the source code.

% Generated from spec:/rtems/task/if/argument

```{index} rtems_task_argument
```

(InterfaceRtemsTaskArgument)=

### rtems_task_argument

This integer type represents task argument values.

```{eval-rst}
.. rubric:: NOTES:
```

The type is an architecture-specific unsigned integer type which is large
enough to represent pointer values and 32-bit unsigned integers.

% Generated from spec:/rtems/userext/if/task-begin

```{index} rtems_task_begin_extension
```

(InterfaceRtemsTaskBeginExtension)=

### rtems_task_begin_extension

Task begin extensions are invoked when a task begins execution.

```{eval-rst}
.. rubric:: PARAMETERS:
```

`executing`
: This parameter is the {term}`TCB` of the executing thread.

```{eval-rst}
.. rubric:: NOTES:
```

The task begin extensions are invoked in {term}`extension forward order`.

Task begin extensions are invoked with thread dispatching enabled. This allows
the use of dynamic memory allocation, creation of POSIX keys, and use of C++
thread-local storage. Blocking synchronization primitives are allowed also.

The task begin extensions are invoked before the global construction.

The task begin extensions may be called as a result of a task restart through
{ref}`InterfaceRtemsTaskRestart`.

% Generated from spec:/rtems/task/if/config

```{index} rtems_task_config
```

(InterfaceRtemsTaskConfig)=

### rtems_task_config

This structure defines the configuration of a task constructed by
{ref}`InterfaceRtemsTaskConstruct`.

```{eval-rst}
.. rubric:: MEMBERS:
```

name

: This member defines the name of the task.

initial_priority

: This member defines the initial priority of the task.

storage_area

: This member shall point to the task storage area begin. The task storage area
  will contain the task stack, the thread-local storage, and the floating-point
  context on architectures with a separate floating-point context.

  The task storage area begin address and size should be aligned by
  {c:macro}`RTEMS_TASK_STORAGE_ALIGNMENT`. To avoid memory waste, use
  {c:func}`RTEMS_ALIGNED` and {c:macro}`RTEMS_TASK_STORAGE_ALIGNMENT` to
  enforce the recommended alignment of a statically allocated task storage
  area.

storage_size

: This member defines size of the task storage area in bytes. Use the
  {ref}`InterfaceRTEMSTASKSTORAGESIZE` macro to determine the recommended task
  storage area size.

maximum_thread_local_storage_size

: This member defines the maximum thread-local storage size supported by the
  task storage area. Use {c:func}`RTEMS_ALIGN_UP` and
  {c:macro}`RTEMS_TASK_STORAGE_ALIGNMENT` to adjust the size to meet the
  minimum alignment requirement of a thread-local storage area used to
  construct a task.

  If the value is less than the actual thread-local storage size, then the task
  construction by {ref}`InterfaceRtemsTaskConstruct` fails.

  If the is less than the task storage area size, then the task construction by
  {ref}`InterfaceRtemsTaskConstruct` fails.

  The actual thread-local storage size is determined when the application
  executable is linked. The `rtems-exeinfo` command line tool included in the
  RTEMS Tools can be used to obtain the thread-local storage size and alignment
  of an application executable.

  The application may configure the maximum thread-local storage size for all
  threads explicitly through the
  {ref}`CONFIGURE_MAXIMUM_THREAD_LOCAL_STORAGE_SIZE` configuration option.

storage_free

: This member defines the optional handler to free the task storage area. It is
  called on exactly two mutually exclusive occasions. Firstly, when the task
  construction aborts due to a failed task create extension, or secondly, when
  the task is deleted. It is called from task context under protection of the
  object allocator lock. It is allowed to call {c:func}`free` in this handler.
  If handler is [NULL](https://en.cppreference.com/w/c/types/NULL), then no
  action will be performed.

initial_modes

: This member defines the initial modes of the task.

attributes

: This member defines the attributes of the task.

% Generated from spec:/rtems/userext/if/task-create

```{index} rtems_task_create_extension
```

(InterfaceRtemsTaskCreateExtension)=

### rtems_task_create_extension

Task create extensions are invoked when a task is created.

```{eval-rst}
.. rubric:: PARAMETERS:
```

`executing`
: This parameter is the {term}`TCB` of the executing thread. When the idle
  thread is created, the executing thread is equal to
  [NULL](https://en.cppreference.com/w/c/types/NULL).

`created`
: This parameter is the {term}`TCB` of the created thread.

```{eval-rst}
.. rubric:: RETURN VALUES:
```

Returns true, if the task create extension was successful, otherwise false.

```{eval-rst}
.. rubric:: NOTES:
```

The task create extensions are invoked in {term}`extension forward order`.

The task create extensions are invoked after a new task has been completely
initialized, but before it is started.

While normal tasks are created, the executing thread is the owner of the object
allocator mutex. The object allocator mutex allows nesting, so the normal
memory allocation routines can be used allocate memory for the created thread.

If the task create extension returns {c:macro}`false`, then the task create
operation stops immediately and the entire task create operation will fail. In
this case, all task delete extensions are invoked, see
{ref}`InterfaceRtemsTaskDeleteExtension`.

% Generated from spec:/rtems/userext/if/task-delete

```{index} rtems_task_delete_extension
```

(InterfaceRtemsTaskDeleteExtension)=

### rtems_task_delete_extension

Task delete extensions are invoked when a task is deleted.

```{eval-rst}
.. rubric:: PARAMETERS:
```

`executing`
: This parameter is the {term}`TCB` of the executing thread. If the idle thread
  is created and one of the initial task create extension fails, then the
  executing thread is equal to
  [NULL](https://en.cppreference.com/w/c/types/NULL).

`created`
: This parameter is the {term}`TCB` of the deleted thread. The executing and
  deleted arguments are never equal.

```{eval-rst}
.. rubric:: NOTES:
```

The task delete extensions are invoked in {term}`extension reverse order`.

The task delete extensions are invoked by task create directives before an
attempt to allocate a {term}`TCB` is made.

If a task create extension failed, then a task delete extension may be invoked
without a previous invocation of the corresponding task create extension of the
extension set.

% Generated from spec:/rtems/task/if/entry

```{index} rtems_task_entry
```

(InterfaceRtemsTaskEntry)=

### rtems_task_entry

This type defines the {term}`task entry` point of an RTEMS task.

% Generated from spec:/rtems/userext/if/task-exitted

```{index} rtems_task_exitted_extension
```

(InterfaceRtemsTaskExittedExtension)=

### rtems_task_exitted_extension

Task exitted extensions are invoked when a task entry returns.

```{eval-rst}
.. rubric:: PARAMETERS:
```

`executing`
: This parameter is the {term}`TCB` of the executing thread.

```{eval-rst}
.. rubric:: NOTES:
```

The task exitted extensions are invoked in {term}`extension forward order`.

% Generated from spec:/rtems/type/if/priority

```{index} rtems_task_priority
```

(InterfaceRtemsTaskPriority)=

### rtems_task_priority

This integer type represents task priorities of the Classic API.

% Generated from spec:/rtems/userext/if/task-restart

```{index} rtems_task_restart_extension
```

(InterfaceRtemsTaskRestartExtension)=

### rtems_task_restart_extension

Task restart extensions are invoked when a task restarts.

```{eval-rst}
.. rubric:: PARAMETERS:
```

`executing`
: This parameter is the {term}`TCB` of the executing thread.

`restarted`
: This parameter is the {term}`TCB` of the executing thread. Yes, the executing
  thread.

```{eval-rst}
.. rubric:: NOTES:
```

The task restart extensions are invoked in {term}`extension forward order`.

The task restart extensions are invoked in the context of the restarted thread
right before the execution context is reloaded. The thread stack reflects the
previous execution context.

Thread restart and delete requests issued by restart extensions lead to
recursion.

% Generated from spec:/rtems/userext/if/task-start

```{index} rtems_task_start_extension
```

(InterfaceRtemsTaskStartExtension)=

### rtems_task_start_extension

Task start extensions are invoked when a task was made ready for the first
time.

```{eval-rst}
.. rubric:: PARAMETERS:
```

`executing`
: This parameter is the {term}`TCB` of the executing thread.

`started`
: This parameter is the {term}`TCB` of the started thread.

```{eval-rst}
.. rubric:: NOTES:
```

The task start extensions are invoked in {term}`extension forward order`.

In SMP configurations, the thread may already run on another processor before
the task start extensions are actually invoked. Task switch and task begin
extensions may run before or in parallel with the thread start extension in SMP
configurations, see {ref}`InterfaceRtemsTaskSwitchExtension` and
{ref}`InterfaceRtemsTaskBeginExtension`.

% Generated from spec:/rtems/userext/if/task-switch

```{index} rtems_task_switch_extension
```

(InterfaceRtemsTaskSwitchExtension)=

### rtems_task_switch_extension

Task switch extensions are invoked when a thread switch from an executing
thread to a heir thread takes place.

```{eval-rst}
.. rubric:: PARAMETERS:
```

`executing`
: This parameter is the {term}`TCB` of the executing thread. In SMP
  configurations, this is the previously executing thread also known as the
  ancestor thread.

`heir`
: This parameter is the {term}`TCB` of the heir thread. In SMP configurations,
  this is the executing thread.

```{eval-rst}
.. rubric:: NOTES:
```

The task switch extensions are invoked in {term}`extension forward order`.

The invocation conditions of the task switch extensions depend on whether RTEMS
was built with SMP support enabled or disabled. A user must pay attention to
the differences to correctly implement a task switch extension.

Where the system was built with SMP support disabled, the task switch
extensions are invoked before the context switch from the currently executing
thread to the heir thread. The `executing` is a pointer to the {term}`TCB` of
the currently executing thread. The `heir` is a pointer to the TCB of the heir
thread. The context switch initiated through the multitasking start is not
covered by the task switch extensions.

Where the system was built with SMP support enabled, the task switch extensions
are invoked after the context switch to the heir thread. The `executing` is a
pointer to the TCB of the previously executing thread. Despite the name, this
is not the currently executing thread. The `heir` is a pointer to the TCB of
the newly executing thread. This is the currently executing thread. The context
switches initiated through the multitasking start are covered by the task
switch extensions. The reason for the differences to uniprocessor
configurations is that the context switch may update the heir thread of the
processor. The task switch extensions are invoked with maskable interrupts
disabled and with ownership of a processor-specific SMP lock. Task switch
extensions may run in parallel on multiple processors. It is recommended to use
thread-local or processor-specific data structures for task switch extensions.
A global SMP lock should be avoided for performance reasons, see
{ref}`InterfaceRtemsInterruptLockInitialize`.

% Generated from spec:/rtems/userext/if/task-terminate

```{index} rtems_task_terminate_extension
```

(InterfaceRtemsTaskTerminateExtension)=

### rtems_task_terminate_extension

Task terminate extensions are invoked when a task terminates.

```{eval-rst}
.. rubric:: PARAMETERS:
```

`executing`
: This parameter is the {term}`TCB` of the executing thread. This is the
  terminating thread.

```{eval-rst}
.. rubric:: NOTES:
```

The task terminate extensions are invoked in {term}`extension reverse order`.

The task terminate extensions are invoked in the context of the terminating
thread right before the thread dispatch to the heir thread should take place.
The thread stack reflects the previous execution context. The POSIX cleanup and
key destructors execute in this context.

Thread restart and delete requests issued by terminate extensions lead to
recursion.

% Generated from spec:/rtems/task/if/visitor

```{index} rtems_task_visitor
```

(InterfaceRtemsTaskVisitor)=

### rtems_task_visitor

Visitor routines invoked by {ref}`InterfaceRtemsTaskIterate` shall have this
type.

% Generated from spec:/rtems/task/if/tcb

```{index} rtems_tcb
```

(InterfaceRtemsTcb)=

### rtems_tcb

This structure represents the {term}`TCB`.

% Generated from spec:/rtems/type/if/time-of-day

```{index} rtems_time_of_day
```

(InterfaceRtemsTimeOfDay)=

### rtems_time_of_day

This type represents Classic API calendar times.

```{eval-rst}
.. rubric:: MEMBERS:
```

year
: This member contains the year A.D.

month
: This member contains the month of the year with values from 1 to 12.

day
: This member contains the day of the month with values from 1 to 31.

hour
: This member contains the hour of the day with values from 0 to 23.

minute
: This member contains the minute of the hour with values from 0 to 59.

second
: This member contains the second of the minute with values from 0 to 59.

ticks
: This member contains the clock tick of the second with values from 0 to
  {ref}`InterfaceRtemsClockGetTicksPerSecond` minus one.

% Generated from spec:/rtems/timer/if/information

```{index} rtems_timer_information
```

(InterfaceRtemsTimerInformation)=

### rtems_timer_information

The structure contains information about a timer.

```{eval-rst}
.. rubric:: MEMBERS:
```

the_class
: The timer class member indicates how the timer was most recently fired.

initial
: This member indicates the initial requested interval.

start_time
: This member indicates the time the timer was initially scheduled. The time is
  in clock ticks since the clock driver initialization or the last clock tick
  counter overflow.

stop_time
: This member indicates the time the timer was scheduled to fire. The time is
  in clock ticks since the clock driver initialization or the last clock tick
  counter overflow.

% Generated from spec:/rtems/timer/if/service-routine

```{index} rtems_timer_service_routine
```

(InterfaceRtemsTimerServiceRoutine)=

### rtems_timer_service_routine

This type defines the return type of routines which can be fired by directives
of the Timer Manager.

```{eval-rst}
.. rubric:: DESCRIPTION:
```

This type can be used to document timer service routines in the source code.

% Generated from spec:/rtems/timer/if/service-routine-entry

```{index} rtems_timer_service_routine_entry
```

(InterfaceRtemsTimerServiceRoutineEntry)=

### rtems_timer_service_routine_entry

This type defines the prototype of routines which can be fired by directives of
the Timer Manager.

% Generated from spec:/rtems/intr/if/vector-number

```{index} rtems_vector_number
```

(InterfaceRtemsVectorNumber)=

### rtems_vector_number

This integer type represents interrupt vector numbers.
