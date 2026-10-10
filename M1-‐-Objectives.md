# M1 - Features
## Event>Overview 
### Volunteer :
- Current GT-Mission (title, time, description, "See on Map" btn)
- Next GT-Mission (title, time, "See on Map" btn) 
- Missions (list of non-GT Missions)
- Planning (list of GT-Missions)
### Manager : 
- Current GT-Mission (title, time, desc, who checked-in auto with GPS),
- Next GT-Mission, 
- Missions,
- Planning
## Event>People (OR)
Tab Participants :
- Promote to Manager, Demote to Volunteer
## Event>Map (OR, VM)
- Implement a minimal version of the map, on which we can only see the GT-missions
- Organizer sees all teams' GT-Missions 

## Map Field Component (for event creation, new mission)
- Minimal small block component, that allows pinpointing on the map, and select the LatLng. 
- Location name can be found with LatLng and android Geocoder  

# M1 - Technical Restrictions  
- Mission : only Manager assign to only its Team (all members)
- Mission can either be GeoTimed, or non-GeoTimed (can't be only timed, nor only geolocalized)
- 2 GT-Mission can never overlap in time in a team
- A MembershipRequest can be withdrawed only before it is accepted
- A MembershipRequest decision (accept/reject) can't be changed
- A team has 1 manager max. 

# To be done 100% on sunday evening : 
Sprint 2 (2p) : 
- [ ] Define GPS check-in logic and architecture, as well as plan Sprint 2 (2p)

Sprint 1 Callback (5p) : 
- [ ] Check what features haven't been implemented at all for the Sprint 1 to be functional - p.ex. "Missions can be created but can't be read" (1p)
- [ ] Implement RepositoryProviders (1p)
- [ ] Make sure each screen correctly uses their viewModel (1p)
- [ ] Refactor (2p) : 
  - [ ] Extract reused Components (tabBar, cards, buttons, etc...) (1p)
  - [ ] Make sure every screen is a Scaffold (ask LLM for good practice in Jetpack Compose) (1p)