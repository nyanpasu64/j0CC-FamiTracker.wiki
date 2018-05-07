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

HertzDevil da6767c:
```
CSoundGen::BeginPlayer(std::unique_ptr<CPlayerCursor,std::default_delete<CPlayerCursor> > Pos) Line 610                                                                                                   
CSoundGen::ApplyGlobalState() Line 624                                                                                                                                                                    
CSoundDriver::LoadSoundState(const CSongState & state) Line 200                                                                                                                                           
CSoundDriver::ForeachTrack<void <lambda>(CChannelHandler &, CTrackerChannel &, chan_id_t) >(CSoundDriver::LoadSoundState::__l2::void <lambda>(CChannelHandler &, CTrackerChannel &, chan_id_t) f) Line 111
CSoundDriver::LoadSoundState::__l2::<lambda>(CChannelHandler & ch, CTrackerChannel & tr, chan_id_t id) Line 198                                                                                           
	CChannelHandler::ApplyChannelState(const stChannelState & State) Line 209                                                                                                                                 
	CChannelHandlerN163::HandleInstrument(bool Trigger, bool NewInstrument) Line 100                                                                                                                          
	CChannelHandler::HandleInstrument(bool Trigger, bool NewInstrument) Line 448                                                                                                                              
	CSeqInstHandlerN163::LoadInstrument(std::shared_ptr<CInstrument> pInst) Line 46                                                                                                                           

	CChannelHandler::ApplyChannelState(const stChannelState & State) Line 214                                                                                                                                 
	CChannelHandlerN163::HandleEffect(effect_t EffNum, unsigned char EffParam) Line 85                                                                                                                        

CSoundDriver::Tick() Line 211                                                                                                                                                                             
CSoundDriver::UpdateChannels() Line 298                                                                                                                                                                   
CSoundDriver::ForeachTrack<void <lambda>(CChannelHandler &, CTrackerChannel &, chan_id_t) >(CSoundDriver::UpdateChannels::__l2::void <lambda>(CChannelHandler &, CTrackerChannel &, chan_id_t) f) Line 111
CSoundDriver::UpdateChannels::__l2::<lambda>(CChannelHandler & Chan, CTrackerChannel & TrackerChan, chan_id_t ID) Line 288                                                                                
CChannelHandler::PlayNote(stChanNote NoteData) Line 281                                                                                                                                                   
CChannelHandler::HandleNoteData(stChanNote & NoteData) Line 366                                                                                                                                           
CChannelHandlerN163::HandleEffect(effect_t EffNum, unsigned char EffParam) Line 85                                                                                                                        
```

Test Case: [n163-zxx-validation.zip](https://github.com/nyanpasu64/j0CC-FamiTracker/files/1978850/n163-zxx-validation.zip)

The first 2 calls do not occur on `N163 Zxx Validation (Row 4).0cc` and the bug reappears.
