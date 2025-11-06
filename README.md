# ElevenLabs API Integration Guide

Simple guide on how we integrate ElevenLabs APIs in our application.

**Base URL**: `https://api.elevenlabs.io/v1`  
**Authentication**: All requests need `xi-api-key` header

---

## What We Need

### Environment Variables

```env
ELEVENLABS_API_KEY=sk_xxxxxxxxxxxxx
ELEVENLABS_AGENT_ID=agent_xxxxx
ELEVENLABS_PHONE_NUMBER_ID=phone_xxxxx
PUBLIC_API_BASE=https://your-domain.com
```

---

## APIs We Use

### 1. Get Conversations (Call History)

**What it does**: Gets list of all calls/conversations

**Endpoint**: `GET /v1/convai/conversations`

**What we send**:

- Headers: `xi-api-key`
- Query params: `page_size`, `agent_id`, `call_start_after_unix`, etc.

**What we get**: List of conversations with call details, transcripts, success status

**Where we use it**:

- `backend/src/services/elevenlabs.service.js` → `getConversations()`
- Shows call history in dashboard
- Calculates statistics (calls today, success rate, etc.)

**Code**:

```javascript
export async function getConversations(params = {}) {
  if (!elevenClient) {
    console.warn(
      "[ElevenLabs] API key not configured, returning empty conversations"
    );
    return {
      conversations: [],
      has_more: false,
      next_cursor: null,
    };
  }

  try {
    const {
      cursor = null,
      agent_id = null,
      call_successful = null,
      call_start_before_unix = null,
      call_start_after_unix = null,
      user_id = null,
      page_size = 30,
      summary_mode = "exclude",
      search = null,
    } = params;

    const queryParams = new URLSearchParams();

    if (cursor) queryParams.append("cursor", cursor);
    if (agent_id) queryParams.append("agent_id", agent_id);
    if (call_successful) queryParams.append("call_successful", call_successful);
    if (call_start_before_unix)
      queryParams.append("call_start_before_unix", call_start_before_unix);
    if (call_start_after_unix)
      queryParams.append("call_start_after_unix", call_start_after_unix);
    if (user_id) queryParams.append("user_id", user_id);
    if (page_size) queryParams.append("page_size", page_size.toString());
    if (summary_mode) queryParams.append("summary_mode", summary_mode);
    if (search) queryParams.append("search", search);

    const url = `${ELEVENLABS_BASE_URL}/v1/convai/conversations${
      queryParams.toString() ? `?${queryParams.toString()}` : ""
    }`;

    const response = await fetch(url, {
      method: "GET",
      headers: {
        "xi-api-key": elevenClient.apiKey,
        "Content-Type": "application/json",
      },
    });

    if (!response.ok) {
      throw new Error(
        `ElevenLabs API error: ${response.status} ${response.statusText}`
      );
    }

    const data = await response.json();
    return data;
  } catch (error) {
    console.error("[ElevenLabs] Error fetching conversations:", error);
    throw error;
  }
}
```

---

### 2. Get Single Conversation Details

**What it does**: Gets full details of one specific call

**Endpoint**: `GET /v1/convai/conversations/{conversationId}`

**What we send**: Conversation ID

**What we get**: Full transcript, call duration, success status, metadata

**Where we use it**:

- `backend/src/services/elevenlabs.service.js` → `getConversationDetails()`
- View detailed call information

**Code**:

```javascript
export async function getConversationDetails(conversationId) {
  if (!elevenClient) {
    console.warn("[ElevenLabs] API key not configured, returning null");
    return null;
  }

  try {
    const url = `${ELEVENLABS_BASE_URL}/v1/convai/conversations/${conversationId}`;

    const response = await fetch(url, {
      method: "GET",
      headers: {
        "xi-api-key": elevenClient.apiKey,
        "Content-Type": "application/json",
      },
    });

    if (!response.ok) {
      throw new Error(
        `ElevenLabs API error: ${response.status} ${response.statusText}`
      );
    }

    const data = await response.json();
    return data;
  } catch (error) {
    console.error("[ElevenLabs] Error fetching conversation details:", error);
    throw error;
  }
}
```

---

### 3. Get Call Audio

**What it does**: Gets audio recording of a call

**Endpoint**: `GET /v1/convai/conversations/{conversationId}/audio`

**What we send**: Conversation ID

**What we get**: Audio file URL or audio stream

**Where we use it**:

- `backend/src/services/elevenlabs.service.js` → `getConversationAudio()`
- Play call recordings in UI

**Code**:

```javascript
export async function getConversationAudio(conversationId) {
  if (!elevenClient) {
    console.warn(
      "[ElevenLabs] API key not configured, returning mock audio URL"
    );
    return "https://example.com/mock-audio.mp3";
  }

  try {
    const url = `${ELEVENLABS_BASE_URL}/v1/convai/conversations/${conversationId}/audio`;

    const response = await fetch(url, {
      method: "GET",
      headers: {
        "xi-api-key": elevenClient.apiKey,
        Accept: "application/json",
      },
    });

    if (!response.ok) {
      throw new Error(
        `ElevenLabs API error: ${response.status} ${response.statusText}`
      );
    }

    const contentType = response.headers.get("content-type");

    if (contentType && contentType.includes("audio/")) {
      return `${url}?api_key=${elevenClient.apiKey}`;
    } else {
      const data = await response.json();
      return data.audio_url || data.url || data;
    }
  } catch (error) {
    console.error("[ElevenLabs] Error fetching conversation audio:", error);
    throw error;
  }
}
```

---

### 4. Upload File to Knowledge Base

**What it does**: Uploads a file (PDF, DOCX, TXT) to agent's knowledge base

**Endpoint**: `POST /v1/convai/knowledge-base`

**What we send**:

- Form data with file
- `agent_id` (optional)

**What we get**: Document ID

**Where we use it**:

- `backend/src/services/knowledge-base.service.js` → `uploadFileToKnowledgeBase()`
- Users upload company docs via Knowledge Base Manager

**Code**:

```javascript
export async function uploadFileToKnowledgeBase(file, agentId) {
  try {
    const formData = new FormData();
    formData.append("file", Buffer.from(file.buffer), {
      filename: file.name,
      contentType: file.type,
    });
    if (agentId) {
      formData.append("agent_id", agentId);
    }

    const response = await axios.post(
      `${ELEVENLABS_API_BASE}/convai/knowledge-base`,
      formData,
      {
        headers: {
          "xi-api-key": process.env.ELEVENLABS_API_KEY,
          ...formData.getHeaders(),
        },
      }
    );

    const result = response.data;
    return result;
  } catch (error) {
    console.error("[Knowledge Base] Error uploading file:", error);
    if (error.response) {
      throw new Error(
        `ElevenLabs API error: ${error.response.status} ${
          error.response.statusText
        } - ${JSON.stringify(error.response.data)}`
      );
    }
    throw error;
  }
}
```

---

### 5. Add URL to Knowledge Base

**What it does**: Adds a webpage URL to knowledge base (ElevenLabs scrapes it)

**Endpoint**: `POST /v1/convai/knowledge-base`

**What we send**:

- Form data with `url`
- `agent_id` (optional)

**What we get**: Document ID

**Where we use it**:

- `backend/src/services/knowledge-base.service.js` → `addUrlToKnowledgeBase()`
- Users add FAQ pages, help docs via URL

**Code**:

```javascript
export async function addUrlToKnowledgeBase(url, agentId) {
  try {
    const formData = new FormData();
    formData.append("url", url);
    if (agentId) {
      formData.append("agent_id", agentId);
    }

    const response = await axios.post(
      `${ELEVENLABS_API_BASE}/convai/knowledge-base`,
      formData,
      {
        headers: {
          "xi-api-key": process.env.ELEVENLABS_API_KEY,
          ...formData.getHeaders(),
        },
      }
    );

    const result = response.data;
    return result;
  } catch (error) {
    console.error("[Knowledge Base] Error adding URL:", error);
    if (error.response) {
      throw new Error(
        `ElevenLabs API error: ${error.response.status} ${
          error.response.statusText
        } - ${JSON.stringify(error.response.data)}`
      );
    }
    throw error;
  }
}
```

---

### 6. Add Text to Knowledge Base

**What it does**: Adds plain text directly to knowledge base

**Endpoint**: `POST /v1/convai/knowledge-base`

**What we send**:

- Form data with text file
- `name` and `agent_id` (optional)

**What we get**: Document ID

**Where we use it**:

- `backend/src/services/knowledge-base.service.js` → `addTextToKnowledgeBase()`
- Users manually enter company information

**Code**:

```javascript
export async function addTextToKnowledgeBase(text, title, agentId) {
  try {
    const formData = new FormData();
    const textBuffer = Buffer.from(text);
    const textStream = Readable.from(textBuffer);

    formData.append("file", textStream, {
      filename: title ? `${title}.txt` : "document.txt",
      contentType: "text/plain",
      knownLength: textBuffer.length,
    });

    if (agentId) {
      formData.append("agent_id", agentId);
    }
    if (title) {
      formData.append("name", title);
    }

    const response = await axios.post(
      `${ELEVENLABS_API_BASE}/convai/knowledge-base`,
      formData,
      {
        headers: {
          "xi-api-key": process.env.ELEVENLABS_API_KEY,
          ...formData.getHeaders(),
        },
      }
    );

    const result = response.data;
    return result;
  } catch (error) {
    console.error("[Knowledge Base] Error adding text:", error);
    if (error.response) {
      throw new Error(
        `ElevenLabs API error: ${error.response.status} ${
          error.response.statusText
        } - ${JSON.stringify(error.response.data)}`
      );
    }
    throw error;
  }
}
```

---

### 7. Get Agent Details

**What it does**: Gets agent configuration and existing knowledge base documents

**Endpoint**: `GET /v1/convai/agents/{agentId}`

**What we send**: Agent ID

**What we get**: Agent info, voice settings, existing document IDs

**Where we use it**:

- `backend/src/services/knowledge-base.service.js` → `getAgentDetails()`
- Before updating agent, we get existing documents to keep them

**Code**:

```javascript
export async function getAgentDetails(agentId) {
  try {
    const response = await axios.get(
      `${ELEVENLABS_API_BASE}/convai/agents/${agentId}`,
      {
        headers: {
          "xi-api-key": process.env.ELEVENLABS_API_KEY,
        },
      }
    );

    const result = response.data;
    return result;
  } catch (error) {
    console.error("[Knowledge Base] Error getting agent details:", error);
    if (error.response) {
      throw new Error(
        `ElevenLabs API error: ${error.response.status} ${
          error.response.statusText
        } - ${JSON.stringify(error.response.data)}`
      );
    }
    throw error;
  }
}
```

---

### 8. Update Agent Knowledge Base

**What it does**: Links knowledge base documents to agent

**Endpoint**: `POST /v1/convai/agents/{agentId}/update`

**What we send**:

- JSON body with `knowledge_base_document_ids` array

**What we get**: Updated agent info

**Where we use it**:

- `backend/src/services/knowledge-base.service.js` → `updateAgentKnowledgeBase()`
- After uploading new document, we add it to agent's knowledge base

**Code**:

```javascript
export async function updateAgentKnowledgeBase(agentId, newDocumentId) {
  try {
    // First, get the agent's current knowledge base documents
    const agentDetails = await getAgentDetails(agentId);

    // Get existing document IDs, default to empty array if not set
    const existingDocIds = agentDetails.knowledge_base_document_ids || [];

    // Add the new document ID if it's not already there
    const updatedDocIds = [...existingDocIds];
    if (!updatedDocIds.includes(newDocumentId)) {
      updatedDocIds.push(newDocumentId);
    }

    const response = await axios.post(
      `${ELEVENLABS_API_BASE}/convai/agents/${agentId}/update`,
      {
        knowledge_base_document_ids: updatedDocIds,
      },
      {
        headers: {
          "Content-Type": "application/json",
          "xi-api-key": process.env.ELEVENLABS_API_KEY,
        },
      }
    );

    const result = response.data;
    return result;
  } catch (error) {
    console.error("[Knowledge Base] Error updating agent:", error);
    if (error.response) {
      throw new Error(
        `ElevenLabs API error: ${error.response.status} ${
          error.response.statusText
        } - ${JSON.stringify(error.response.data)}`
      );
    }
    throw error;
  }
}
```

---

### 9. Make Outbound Call

**What it does**: Starts a phone call using ElevenLabs agent

**Endpoint**: `POST /v1/convai/twilio/outbound-call`

**What we send**:

```json
{
  "agent_id": "agent_xxxxx",
  "agent_phone_number_id": "phone_xxxxx",
  "to_number": "+1234567890",
  "conversation_initiation_webhook_url": "https://your-domain.com/api/elevenlabs/webhook?leadCallId=123",
  "post_call_webhook_url": "https://your-domain.com/api/elevenlabs/post-call?leadCallId=123"
}
```

**What we get**: Call ID and status

**Where we use it**:

- `backend/src/services/crm.service.js` → Auto-call scheduling
- Automatically calls leads from CRM

**Code**:

```javascript
// Use ElevenLabs Twilio outbound call API
const response = await fetch(
  "https://api.elevenlabs.io/v1/convai/twilio/outbound-call",
  {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "xi-api-key": process.env.ELEVENLABS_API_KEY,
    },
    body: JSON.stringify({
      agent_id: process.env.ELEVENLABS_AGENT_ID,
      agent_phone_number_id: process.env.ELEVENLABS_PHONE_NUMBER_ID,
      to_number: job.phone,
      conversation_initiation_webhook_url: `${process.env.PUBLIC_API_BASE}/api/elevenlabs/webhook?leadCallId=${job.id}`,
      post_call_webhook_url: `${process.env.PUBLIC_API_BASE}/api/elevenlabs/post-call?leadCallId=${job.id}`,
    }),
  }
);

if (!response.ok) {
  const errorText = await response.text();
  throw new Error(
    `ElevenLabs Twilio API error: ${response.status} ${response.statusText} - ${errorText}`
  );
}

const callData = await response.json();
```

---

## Webhooks (Our Endpoints)

These are endpoints in **our app** that ElevenLabs calls.

### 10. Conversation Initiation Webhook

**What it does**: ElevenLabs calls this before starting a call to get personalized data

**Our Endpoint**: `POST /api/elevenlabs/webhook`

**What ElevenLabs sends**:

```json
{
  "caller_id": "+1234567890",
  "agent_id": "agent_xxxxx",
  "call_sid": "CAxxxxx"
}
```

**What we return**:

```json
{
  "type": "conversation_initiation_client_data",
  "dynamic_variables": {
    "customer_name": "John Doe",
    "customer_email": "john@example.com",
    "company_name": "FlowCraft"
  },
  "conversation_config_override": {
    "agent": {
      "prompt": { "prompt": "You are calling John Doe..." },
      "first_message": "Hello John..."
    }
  }
}
```

**Where we use it**:

- `backend/src/app.js` → `/api/elevenlabs/webhook`
- Personalizes each call with lead information

**Code**:

```javascript
app.post("/api/elevenlabs/webhook", async (req, res) => {
  try {
    const { caller_id, agent_id, called_number, call_sid } = req.body;
    const leadCallId = req.query.leadCallId;

    // Get dynamic AI caller configuration
    const aiConfig = await getAiCallerConfig();

    let lead = null;

    // First try to find lead by leadCallId if provided
    if (leadCallId) {
      const leadCall = await prisma.leadCall.findUnique({
        where: { id: leadCallId },
        include: { lead: true },
      });
      if (leadCall && leadCall.lead) {
        lead = leadCall.lead;
      }
    }

    // Fallback: Find lead by phone number if not found via leadCallId
    if (!lead && caller_id) {
      lead = await prisma.lead.findFirst({
        where: { phone: caller_id },
        orderBy: { createdAt: "desc" },
      });
    }

    if (!lead) {
      // Return default data if no lead found
      return res.json({
        type: "conversation_initiation_client_data",
        dynamic_variables: {
          customer_name: "Valued Customer",
          appointment_status: "pending",
          company_name: aiConfig.companyName,
        },
        conversation_config_override: {
          agent: {
            prompt: {
              prompt: aiConfig.agentPrompt,
            },
            first_message: aiConfig.firstMessage,
            language: aiConfig.language,
          },
        },
      });
    }

    // Return personalized conversation data
    const response = {
      type: "conversation_initiation_client_data",
      dynamic_variables: {
        customer_name:
          lead.contactName || `${lead.firstName} ${lead.lastName}`.trim(),
        customer_email: lead.email || "",
        customer_company: lead.companyName || "",
        appointment_status: "pending",
        company_name: aiConfig.companyName,
        lead_id: lead.id,
        lead_source:
          lead.provider === "local" ? "Direct" : lead.provider.toUpperCase(),
      },
      conversation_config_override: {
        agent: {
          prompt: {
            prompt: `You are calling ${
              lead.contactName || lead.firstName + " " + lead.lastName
            } from ${aiConfig.companyName}. ${
              lead.companyName ? `They work at ${lead.companyName}. ` : ""
            }${lead.email ? `Their email is ${lead.email}. ` : ""}${
              aiConfig.agentPrompt
            }`,
          },
          first_message: `Hello ${lead.contactName || lead.firstName}, ${
            aiConfig.firstMessage
          }`,
          language: aiConfig.language,
        },
      },
    };

    res.json(response);
  } catch (error) {
    console.error("[ElevenLabs Webhook] Error:", error);
    res.status(500).json({ error: "Internal server error" });
  }
});
```

---

### 11. Post-Call Webhook

**What it does**: ElevenLabs calls this after call ends with results

**Our Endpoint**: `POST /api/elevenlabs/post-call`

**What ElevenLabs sends**:

```json
{
  "call_id": "call_xxxxx",
  "conversation_id": "conv_xxxxx",
  "call_duration_secs": 120,
  "call_successful": "success",
  "transcript": "Full conversation...",
  "transcript_summary": "Summary..."
}
```

**What we do**:

- Update call status in database
- Store transcript
- Create appointment if call was successful
- Update lead status

**Where we use it**:

- `backend/src/app.js` → `/api/elevenlabs/post-call`
- Processes call results after call ends

**Code**:

```javascript
app.post("/api/elevenlabs/post-call", async (req, res) => {
  try {
    const {
      conversation_id,
      call_sid,
      summary,
      transcript,
      outcome,
      call_id,
      called_number,
    } = req.body;

    const leadCallId = req.query.leadCallId;

    // Try to find the lead call by leadCallId first
    let leadCall = null;
    if (leadCallId) {
      leadCall = await prisma.leadCall.findUnique({
        where: { id: leadCallId },
        include: { lead: true },
      });
    }

    // If not found, try by call_sid or call_id
    if (!leadCall && call_sid) {
      leadCall = await prisma.leadCall.findFirst({
        where: { callSid: call_sid },
        include: { lead: true },
      });
    }

    if (leadCall) {
      // Determine call outcome and status
      let callStatus = "failed";
      let shouldCreateAppointment = false;

      if (outcome === "appointment_booked" || outcome === "interested") {
        callStatus = "completed";
        shouldCreateAppointment = true;
      } else if (transcript && transcript.length > 50) {
        callStatus = "completed";
        if (transcript.length > 100) {
          shouldCreateAppointment = true;
        }
      }

      // Update the lead call status
      await prisma.leadCall.update({
        where: { id: leadCall.id },
        data: {
          status: callStatus,
          callSid: call_sid || call_id,
        },
      });

      // Create appointment if there was meaningful conversation
      if (shouldCreateAppointment && transcript && transcript.length > 50) {
        const aiConfig = await getAiCallerConfig();
        const scheduledAt = new Date();
        scheduledAt.setDate(scheduledAt.getDate() + 1);

        await prisma.appointment.create({
          data: {
            leadId: leadCall.leadId,
            leadCallId: leadCall.id,
            title: "Appointment Booked via Call",
            description: `Appointment scheduled during call. Transcript: ${transcript.substring(
              0,
              200
            )}...`,
            scheduledAt: scheduledAt,
            duration: aiConfig.defaultAppointmentDuration,
            status: "scheduled",
            notes: `Call outcome: ${outcome || "completed"}\nSummary: ${
              summary || "No summary available"
            }\nTranscript: ${transcript.substring(0, 500)}`,
          },
        });
      }
    }

    res.status(200).json({ success: true });
  } catch (error) {
    console.error("[ElevenLabs] Post-call webhook error:", error);
    res.status(500).json({ error: "Internal server error" });
  }
});
```

---

## How It All Works Together

### Making a Call:

1. Lead created in CRM
2. System calls ElevenLabs API → `POST /v1/convai/twilio/outbound-call`
3. ElevenLabs calls our webhook → `POST /api/elevenlabs/webhook` (gets lead info)
4. ElevenLabs agent makes the call
5. Call ends
6. ElevenLabs calls our webhook → `POST /api/elevenlabs/post-call` (sends results)
7. We update database with call results

### Adding Knowledge Base:

1. User uploads file/URL/text
2. We call → `POST /v1/convai/knowledge-base` (upload document)
3. We get document ID
4. We call → `GET /v1/convai/agents/{agentId}` (get existing documents)
5. We call → `POST /v1/convai/agents/{agentId}/update` (add new document to agent)
6. Agent can now use this info in calls

### Viewing Calls:

1. User opens dashboard
2. We call → `GET /v1/convai/conversations` (get call list)
3. Display calls with statistics
4. User clicks a call
5. We call → `GET /v1/convai/conversations/{id}` (get details)
6. Display full transcript and audio

---

## Quick Reference

| API                | Method | Purpose            | File Location               |
| ------------------ | ------ | ------------------ | --------------------------- |
| List conversations | GET    | Get call history   | `elevenlabs.service.js`     |
| Get conversation   | GET    | Get call details   | `elevenlabs.service.js`     |
| Get audio          | GET    | Get call recording | `elevenlabs.service.js`     |
| Upload file        | POST   | Add file to KB     | `knowledge-base.service.js` |
| Add URL            | POST   | Add URL to KB      | `knowledge-base.service.js` |
| Add text           | POST   | Add text to KB     | `knowledge-base.service.js` |
| Get agent          | GET    | Get agent info     | `knowledge-base.service.js` |
| Update agent       | POST   | Link docs to agent | `knowledge-base.service.js` |
| Make call          | POST   | Start phone call   | `crm.service.js`            |
| Init webhook       | POST   | Get call data      | `app.js`                    |
| Post-call webhook  | POST   | Receive results    | `app.js`                    |

---

## Common Errors

- **401 Unauthorized**: Check `ELEVENLABS_API_KEY` in `.env`
- **404 Not Found**: Agent ID or conversation ID doesn't exist
- **429 Too Many Requests**: Rate limit exceeded, wait and retry

---

**Last Updated**: January 2025
