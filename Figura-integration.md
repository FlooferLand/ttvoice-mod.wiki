This mod can send its speech data over to your Figura avatar!

Here is example code from my own avatar:

```lua
local mouth = MainModel.Head.Face.Mouth
local mouthSize = vec(11, 5)
local mouthPad = vec(1, 1)  -- 1 pixel padding between each UV face
local speakOffset = vec(mouthSize.x + mouthPad.x, mouthPad.y)

--- Example to shift the UVs based on the audio
--- @param amp number
function pings.talking(amp)
    local uv = vec(0, 0)

    if amp > 0 then
        local talk_1 = (amp > 0.1) and (mouthSize.y + mouthPad.y) or 0.0

        uv.x = uv.x + speakOffset.x;
        uv.y = uv.y + speakOffset.y + mouthSize.y + talk_1;
    end

    -- Applying UVs
    mouth:setUVPixels(uv)
end

if client.isModLoaded("ttvoice") and host:isHost() then
    -- Receives an RMS envelope, normalized in a 0.0 to 1.0 range
    function events.tts_speak(envelope)
        local lastBand = envelope[1] or 0.0
        pings.talking(lastBand)  -- Sends the data to be processed on every client
    end

    -- Or send over the raw data:

    -- function events.tts_speak_raw(frame)
    --     local lastBand = frame[1] or 0.0
    --     pings.talking(lastBand)
    -- end
end


-- If this value ever increases, there is a likely avatar-breaking change
-- You can use this to disable the ttvoice-powered part of your avatar if the returned value is above a number you expect
print(ttvoice:getApiVersion())
```