```cpp
void CSeqInstHandlerN163::LoadInstrument(std::shared_ptr<CInstrument> pInst) {
    pInterface->SetWaveLength(pN163Inst->GetWaveSize());
    pInterface->SetWavePosition(pN163Inst->GetWavePos());
    pInterface->SetWaveCount(pN163Inst->GetWaveCount());
    RequestWaveUpdate();
}

void CChannelHandlerN163::SetWaveLength(int Length) {
    m_iWaveLen = Length;
}

bool CChannelHandlerN163::HandleEffect(effect_t EffNum, unsigned char EffParam) {
    switch (EffNum) {
    case EF_N163_WAVE_BUFFER:
        if (EffParam == 0x7F) {
            m_iWavePos = m_iWavePosOld;
            m_bDisableLoad = false;
        } else {
            if (EffParam + (m_iWaveLen >> 1) > 0x80 - 8 * m_iChannels) break;
            m_iWavePos = EffParam << 1;
            m_bDisableLoad = true;
        }
        if (auto pHandler = dynamic_cast<CSeqInstHandlerN163*>(m_pInstHandler.get()))
            pHandler->RequestWaveUpdate();
        break;
    }
    return true;
}
```

HertzDevil release build :(

```
CSoundDriver::Tick() Line 166
CSoundDriver::UpdateChannels() Line 234
CSoundDriver::ForeachTrack(CSoundDriver::UpdateChannels::__l2::void <lambda>(CChannelHandler &, CTrackerChannel &, stChannelID) f) Line 98
CSoundDriver::UpdateChannels::__l2::<lambda>(CChannelHandler & Chan, CTrackerChannel & TrackerChan, stChannelID ID) Line 247
CChannelHandler::PlayNote(stChanNote NoteData) Line 278
	CChannelHandler::HandleNoteData(stChanNote & NoteData) Line 365
	CChannelHandlerN163::HandleEffect(effect_t EffNum, unsigned char EffParam) Line 89

	CChannelHandler::HandleNoteData(stChanNote & NoteData) Line 422
	CChannelHandlerN163::HandleInstrument(bool Trigger, bool NewInstrument) Line 104
	CChannelHandler::HandleInstrument(bool Trigger, bool NewInstrument) Line 444
	CSeqInstHandlerN163::LoadInstrument(std::shared_ptr<CInstrument> pInst) Line 46
```

<!-- CSoundDriver::Tick() Line 166
CSoundDriver::UpdateChannels() Line 234
CSoundDriver::ForeachTrack(CSoundDriver::UpdateChannels::__l2::void <lambda>(CChannelHandler &, CTrackerChannel &, stChannelID) f) Line 98
CSoundDriver::UpdateChannels::__l2::<lambda>(CChannelHandler & Chan, CTrackerChannel & TrackerChan, stChannelID ID) Line 247
CChannelHandler::PlayNote(stChanNote NoteData) Line 278 -->

