# Analyze BPMN File with Code

This article shows the detail code for BPMN elements and configuration, helping you understand the information behind when you drag-and-drop elements in any BPMN modeling tools.

Table of Contents
- [Analyze BPMN File with Code](#analyze-bpmn-file-with-code)
  - [Blank BPMN File](#blank-bpmn-file)
  - [Adding a Pool](#adding-a-pool)
  - [Adding Two Lanes into the Pool](#adding-two-lanes-into-the-pool)
  - [Create Simple BPMN Diagram Step-by-Step](#create-simple-bpmn-diagram-step-by-step)
    - [Add Start Event: `bpmn:startEvent`](#add-start-event-bpmnstartevent)
    - [Add Task: `bpmn:task`](#add-task-bpmntask)
    - [Add Gateway: `bpmn:exclusiveGateway`](#add-gateway-bpmnexclusivegateway)
    - [Add End Event: `bpmn:endEvent`](#add-end-event-bpmnendevent)
  - [List of Elements in XML Source Code](#list-of-elements-in-xml-source-code)

## Blank BPMN File

When you create one **new** BPMN diagram in a tool, although it's empty in the canvas, there're already numbers of important source code created in the XML format, below is the standard sample:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bpmn:definitions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL" xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI" id="Definitions_NewProcess" targetNamespace="http://bpmn.io/schema/bpmn">
  <bpmn:process id="Process_1" name="New Business Process" isExecutable="false" />
  <bpmndi:BPMNDiagram id="BPMNDiagram_1">
    <bpmndi:BPMNPlane id="BPMNPlane_1" bpmnElement="Process_1" />
  </bpmndi:BPMNDiagram>
</bpmn:definitions>
```

You may see some default meta-data, e.g. process name, process id, etc., once you save the diagram to another name, the process name will be followed, while the id information would be kept unless you explicitly change in the meta-data.

## Adding a Pool

Pool is defined as `bpmn:collaboration` paragraph, as below added before `bpmn:process`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bpmn:definitions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL" xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI" xmlns:dc="http://www.omg.org/spec/DD/20100524/DC" id="Definitions_NewProcess" targetNamespace="http://bpmn.io/schema/bpmn">
  <bpmn:collaboration id="Collaboration_01uefma">
    <bpmn:participant id="Participant_1rdvx7y" processRef="Process_1" />
  </bpmn:collaboration>
  <bpmn:process id="Process_1" name="New Business Process" isExecutable="false" />
  <bpmndi:BPMNDiagram id="BPMNDiagram_1">
    <bpmndi:BPMNPlane id="BPMNPlane_1" bpmnElement="Collaboration_01uefma">
      <bpmndi:BPMNShape id="Participant_1rdvx7y_di" bpmnElement="Participant_1rdvx7y" isHorizontal="true">
        <dc:Bounds x="10" y="-70" width="600" height="250" />
      </bpmndi:BPMNShape>
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
</bpmn:definitions>
```

Since pool is visualized in the canvas, there's `bpmndi:BPMNShape` added and pointing to the pool element, with `bpmnElement` as the unique key.

## Adding Two Lanes into the Pool

The source code is extended as below:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bpmn:definitions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL" xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI" xmlns:dc="http://www.omg.org/spec/DD/20100524/DC" id="Definitions_NewProcess" targetNamespace="http://bpmn.io/schema/bpmn">
  <bpmn:collaboration id="Collaboration_01uefma">
    <bpmn:participant id="Participant_1rdvx7y" processRef="Process_1" />
  </bpmn:collaboration>
  <bpmn:process id="Process_1" name="New Business Process" isExecutable="false">
    <bpmn:laneSet id="LaneSet_1ahhu5v">
      <bpmn:lane id="Lane_1qxrmdo" />
      <bpmn:lane id="Lane_0rp4ihx" />
    </bpmn:laneSet>
  </bpmn:process>
  <bpmndi:BPMNDiagram id="BPMNDiagram_1">
    <bpmndi:BPMNPlane id="BPMNPlane_1" bpmnElement="Collaboration_01uefma">
      <bpmndi:BPMNShape id="Participant_1rdvx7y_di" bpmnElement="Participant_1rdvx7y" isHorizontal="true">
        <dc:Bounds x="10" y="-70" width="600" height="250" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Lane_1qxrmdo_di" bpmnElement="Lane_1qxrmdo" isHorizontal="true">
        <dc:Bounds x="40" y="-70" width="570" height="125" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Lane_0rp4ihx_di" bpmnElement="Lane_0rp4ihx" isHorizontal="true">
        <dc:Bounds x="40" y="55" width="570" height="125" />
      </bpmndi:BPMNShape>
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
</bpmn:definitions>
```

Lane is defined inside `bpmn:process` - not pool - as `bpmn:laneSet`, depending how many lanes you're dividing in the pool, you may have two or more `bpmn:lane` element lines.

Since the lanes are visualized inside the pool, within `bpmnd:BPMNDiagram`, you may see the first lane is start from the same coordinates as pool, but actually they're not having parent-child relationship in the diagram, just draw in the same position. For this example, I create two lanes, then every lane will be half height of the pool height.

## Create Simple BPMN Diagram Step-by-Step

Clear your canvas, do below from scratch.

### Add Start Event: `bpmn:startEvent`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bpmn:definitions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL" xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI" xmlns:dc="http://www.omg.org/spec/DD/20100524/DC" id="Definitions_NewProcess" targetNamespace="http://bpmn.io/schema/bpmn">
  <bpmn:process id="Process_1" name="New Business Process" isExecutable="false">
    <bpmn:laneSet id="LaneSet_1ahhu5v" />
    <bpmn:startEvent id="Event_17dgnv7" />
  </bpmn:process>
  <bpmndi:BPMNDiagram id="BPMNDiagram_1">
    <bpmndi:BPMNPlane id="BPMNPlane_1" bpmnElement="Process_1">
      <bpmndi:BPMNShape id="Event_17dgnv7_di" bpmnElement="Event_17dgnv7">
        <dc:Bounds x="-8" y="-78" width="36" height="36" />
      </bpmndi:BPMNShape>
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
</bpmn:definitions>
```

### Add Task: `bpmn:task`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bpmn:definitions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL" xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI" xmlns:dc="http://www.omg.org/spec/DD/20100524/DC" xmlns:di="http://www.omg.org/spec/DD/20100524/DI" id="Definitions_NewProcess" targetNamespace="http://bpmn.io/schema/bpmn">
  <bpmn:process id="Process_1" name="New Business Process" isExecutable="false">
    <bpmn:laneSet id="LaneSet_1ahhu5v" />
    <bpmn:startEvent id="Event_17dgnv7">
      <bpmn:outgoing>Flow_00ivy4w</bpmn:outgoing>
    </bpmn:startEvent>
    <bpmn:task id="Activity_04l9bwl">
      <bpmn:incoming>Flow_00ivy4w</bpmn:incoming>
    </bpmn:task>
    <bpmn:sequenceFlow id="Flow_00ivy4w" sourceRef="Event_17dgnv7" targetRef="Activity_04l9bwl" />
  </bpmn:process>
  <bpmndi:BPMNDiagram id="BPMNDiagram_1">
    <bpmndi:BPMNPlane id="BPMNPlane_1" bpmnElement="Process_1">
      <bpmndi:BPMNShape id="Event_17dgnv7_di" bpmnElement="Event_17dgnv7">
        <dc:Bounds x="-8" y="-78" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_04l9bwl_di" bpmnElement="Activity_04l9bwl">
        <dc:Bounds x="80" y="-100" width="100" height="80" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="Flow_00ivy4w_di" bpmnElement="Flow_00ivy4w">
        <di:waypoint x="28" y="-60" />
        <di:waypoint x="80" y="-60" />
      </bpmndi:BPMNEdge>
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
</bpmn:definitions>
```

Notice you're started to see the `bpmn:outgoing` within `bpmn:starEvent`, and `bpmn:incoming` within `bpmn:task`, which is defining the flow link added while you creating the task.

### Add Gateway: `bpmn:exclusiveGateway`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bpmn:definitions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL" xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI" xmlns:dc="http://www.omg.org/spec/DD/20100524/DC" xmlns:di="http://www.omg.org/spec/DD/20100524/DI" id="Definitions_NewProcess" targetNamespace="http://bpmn.io/schema/bpmn">
  <bpmn:process id="Process_1" name="New Business Process" isExecutable="false">
    <bpmn:laneSet id="LaneSet_1ahhu5v" />
    <bpmn:startEvent id="Event_17dgnv7">
      <bpmn:outgoing>Flow_00ivy4w</bpmn:outgoing>
    </bpmn:startEvent>
    <bpmn:task id="Activity_04l9bwl">
      <bpmn:incoming>Flow_00ivy4w</bpmn:incoming>
      <bpmn:outgoing>Flow_04awxtl</bpmn:outgoing>
    </bpmn:task>
    <bpmn:sequenceFlow id="Flow_00ivy4w" sourceRef="Event_17dgnv7" targetRef="Activity_04l9bwl" />
    <bpmn:exclusiveGateway id="Gateway_1ltlact">
      <bpmn:incoming>Flow_04awxtl</bpmn:incoming>
    </bpmn:exclusiveGateway>
    <bpmn:sequenceFlow id="Flow_04awxtl" sourceRef="Activity_04l9bwl" targetRef="Gateway_1ltlact" />
  </bpmn:process>
  <bpmndi:BPMNDiagram id="BPMNDiagram_1">
    <bpmndi:BPMNPlane id="BPMNPlane_1" bpmnElement="Process_1">
      <bpmndi:BPMNShape id="Event_17dgnv7_di" bpmnElement="Event_17dgnv7">
        <dc:Bounds x="-8" y="-78" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_04l9bwl_di" bpmnElement="Activity_04l9bwl">
        <dc:Bounds x="80" y="-100" width="100" height="80" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Gateway_1ltlact_di" bpmnElement="Gateway_1ltlact" isMarkerVisible="true">
        <dc:Bounds x="235" y="-85" width="50" height="50" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="Flow_00ivy4w_di" bpmnElement="Flow_00ivy4w">
        <di:waypoint x="28" y="-60" />
        <di:waypoint x="80" y="-60" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_04awxtl_di" bpmnElement="Flow_04awxtl">
        <di:waypoint x="180" y="-60" />
        <di:waypoint x="235" y="-60" />
      </bpmndi:BPMNEdge>
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
</bpmn:definitions>
```

### Add End Event: `bpmn:endEvent`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<bpmn:definitions xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:bpmn="http://www.omg.org/spec/BPMN/20100524/MODEL" xmlns:bpmndi="http://www.omg.org/spec/BPMN/20100524/DI" xmlns:dc="http://www.omg.org/spec/DD/20100524/DC" xmlns:di="http://www.omg.org/spec/DD/20100524/DI" id="Definitions_NewProcess" targetNamespace="http://bpmn.io/schema/bpmn">
  <bpmn:process id="Process_1" name="New Business Process" isExecutable="false">
    <bpmn:laneSet id="LaneSet_1ahhu5v" />
    <bpmn:startEvent id="Event_17dgnv7">
      <bpmn:outgoing>Flow_00ivy4w</bpmn:outgoing>
    </bpmn:startEvent>
    <bpmn:task id="Activity_04l9bwl">
      <bpmn:incoming>Flow_00ivy4w</bpmn:incoming>
      <bpmn:outgoing>Flow_04awxtl</bpmn:outgoing>
    </bpmn:task>
    <bpmn:sequenceFlow id="Flow_00ivy4w" sourceRef="Event_17dgnv7" targetRef="Activity_04l9bwl" />
    <bpmn:exclusiveGateway id="Gateway_1ltlact">
      <bpmn:incoming>Flow_04awxtl</bpmn:incoming>
      <bpmn:outgoing>Flow_0spzrmh</bpmn:outgoing>
    </bpmn:exclusiveGateway>
    <bpmn:sequenceFlow id="Flow_04awxtl" sourceRef="Activity_04l9bwl" targetRef="Gateway_1ltlact" />
    <bpmn:endEvent id="Event_1yyqtip">
      <bpmn:incoming>Flow_0spzrmh</bpmn:incoming>
    </bpmn:endEvent>
    <bpmn:sequenceFlow id="Flow_0spzrmh" sourceRef="Gateway_1ltlact" targetRef="Event_1yyqtip" />
  </bpmn:process>
  <bpmndi:BPMNDiagram id="BPMNDiagram_1">
    <bpmndi:BPMNPlane id="BPMNPlane_1" bpmnElement="Process_1">
      <bpmndi:BPMNShape id="Event_17dgnv7_di" bpmnElement="Event_17dgnv7">
        <dc:Bounds x="-8" y="-78" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Activity_04l9bwl_di" bpmnElement="Activity_04l9bwl">
        <dc:Bounds x="80" y="-100" width="100" height="80" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Gateway_1ltlact_di" bpmnElement="Gateway_1ltlact" isMarkerVisible="true">
        <dc:Bounds x="235" y="-85" width="50" height="50" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNShape id="Event_1yyqtip_di" bpmnElement="Event_1yyqtip">
        <dc:Bounds x="342" y="-78" width="36" height="36" />
      </bpmndi:BPMNShape>
      <bpmndi:BPMNEdge id="Flow_00ivy4w_di" bpmnElement="Flow_00ivy4w">
        <di:waypoint x="28" y="-60" />
        <di:waypoint x="80" y="-60" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_04awxtl_di" bpmnElement="Flow_04awxtl">
        <di:waypoint x="180" y="-60" />
        <di:waypoint x="235" y="-60" />
      </bpmndi:BPMNEdge>
      <bpmndi:BPMNEdge id="Flow_0spzrmh_di" bpmnElement="Flow_0spzrmh">
        <di:waypoint x="285" y="-60" />
        <di:waypoint x="342" y="-60" />
      </bpmndi:BPMNEdge>
    </bpmndi:BPMNPlane>
  </bpmndi:BPMNDiagram>
</bpmn:definitions>
```

## List of Elements in XML Source Code

| Category | Type | Definition in Source Code |
| --- | --- | --- |
| Tasks | Task | `<bpmn:task>` |
| Tasks | User task | `<bpmn:userTask>` |
| Tasks | Service task | `<bpmn:serviceTask>` |
| Tasks | Send task | `<bpmn:sendTask>` |
| Tasks | Receive task | `<bpmn:receiveTask>` |
| Tasks | Manual task | `<bpmn:manualTask>` |
| Tasks | Business rule task | `<bpmn:businessRuleTask>` |
| Tasks | Script task | `<bpmn:scriptTask>` |
| Sub-Processes | Sub-process | `<bpmn:subProcess` |
| Sub-Processes | Call Activity | `<bpmn:callActivity>` |
| Sub-Processes | Transaction | `<bpmn:transaction>` |
| Gateways | Exclusive gateway (XOR) | `<bpmn:exclusiveGateway>` |
| Gateways | Parallel gateway (AND) | `<bpmn:parallelGateway>` |
| Gateways | Inclusive gateway (OR) | `<bpmn:inclusiveGateway>` |
| Gateways | Event-based gateway | `<bpmn:eventBasedGateway>` |
| Gateways | Complex gateway | `<bpmn:complexGateway>` |
| Events | Start event | `<bpmn:startEvent>` |
| Events | End event | `<bpmn:endEvent>` |
| Events | Intermediate throw event | `<bpmn:intermediateThrowEvent>` |
| Events | Message intermediate catch event | `<bpmn:intermediateCatchEvent>` |
| Events | Message intermediate throw event | `<bpmn:intermediateThrowEvent>` |
| Events | Message end event | `<bpmn:endEvent>` |
| Events | Timer intermediate catch event | `<bpmn:intermediateCatchEvent>` |
| Events | Signal intermediate catch event | `<bpmn:intermediateCatchEvent>` |
| Events | Signal intermediate throw event | `<bpmn:intermediateThrowEvent>` |
| Events | Signal end event | `<bpmn:endEvent>` |
| Events | Conditional intermediate catch event | `<bpmn:intermediateCatchEvent>` |
| Events | Link intermediate catch event | `<bpmn:intermediateCatchEvent>` |
| Events | Link intermediate throw event | `<bpmn:intermediateThrowEvent>` |
| Events | Error end event | `<bpmn:endEvent>` |
| Events | Escalation end event | `<bpmn:endEvent>` |
| Events | Terminate end event | `<bpmn:endEvent>` |
| Data & Artifacts | Text annotation | `<bpmn:textAnnotation>` |

> [!Note]
> - `End Event` and `Message End Event` are same in source code.
> - Different "catch" and "throw" events are distinguish from the sub-tag inside the identical `intermediateCatch` and `intermediateThrow`

---

Last updated at 2026-12-05