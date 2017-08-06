Welcome to the SimpleGeant4Programs wiki!

http://geant4.in2p3.fr/IMG/pdf_PhysicsLists.pdf  

Categorization of various physics process  
http://geant4.cern.ch/G4UsersDocuments/UsersGuides/ForApplicationDeveloper/html/TrackingAndPhysics/physicsProcess.html  

Nice link to get the idea of ProposedSteplength Used by navigator  
http://pdg.lbl.gov/2016/AtomicNuclearProperties/  

Useful info for Scintillators  
http://www.qsl.net/k/k0ff/PMT%20Base%20Project/PMT/organics_brochure_2001.pdf  
https://www.science.mcmaster.ca/medphys/images/files/courses/4R06/note4.pdf  
https://www-zeuthen.desy.de/lcdet/Feb_05_WS/talks/rd_lcdet_sim.pdf  

Tutorial about geant4 UserInterface commands  
http://www.tunl.duke.edu/~tajima/geant4/pdf/jun2009b/1/UserInterface.pdf  

Code to get information about Secondary
http://hypernews.slac.stanford.edu/HyperNews/geant4/get/eventtrackmanage/1272/1.html  

` G4Track* theTrack = theStep->GetTrack();

if ( theTrack->GetCurrentStepNumber() == 1 ) {
   if (theTrack->GetParentID()>0 &&
       theTrack->GetParticleDefinition() == G4Electron::ElectronDefinition()) {
       //This is a secondary electron
       G4double x  = theTrack->GetVertexPosition().x();
       G4double y  = theTrack->GetVertexPosition().y();
       G4double z  = theTrack->GetVertexPosition().z();
   }
}
`








