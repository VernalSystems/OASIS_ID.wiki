
# WHY OASIS


    business-hub-central-9999 # [ Signatures, and other annotations ]                       // I am this guy
    ~ {dusk-signal-node-3452 + river-cusp-link-8419}                                        // These are the trust providers who know me, and/or can resolve me
    % [mesa-caliber-shadow-4848]                                                            // this is how you reach me
    . {inbox1}                                                                              // these are the doors you can knock on
    
    another-business-hub-5969 ^ another-authorized-node-3939                                // could be the case, that I don't have public facing doors
                                                                                            // then you can reach the part after ^
                                                                                            // that part (i.e. after ^ will validate me)
    . { somepath/inbox2 }                                                                   // for the part after ^, if you knock on this door
                                                                                            // you will get to me
    
=============================================================================               
    
                                                                                            // 8x = or more -> comment

    mesa-caliber-shadow-4848 :
        [
            [
                [ dusk-signal-node-3452 + river-cusp-link-8419 ] < 
                    [
                        iron-wing-hub-2864 _ 
                                                [
                                                    [ summer-olive-fallback-9291 _ winter-air-glow-1928 ]
                                                    +
                                                    [ ocean-coral-cove-2819 _ global-mist-hub-1827 > global-cloud-world-2838 ]
                                                ]
                    ]
            ] > 
            [ emerald-sky-net-2819 + emerald-sky-net-3845 ]
        ] \ (time metrics)
        ;
        { 
            LIVE UPDATE ZONE 
            [.....]  \ (time metrics)
        }
        ;
        {
            next one... 
        }

=============================================================================

    another-authorized-node-3939 : ....

=============================================================================    
    
    other-route-definition-3892 : ....
    
    
# What will the next guy do?

1. Extract the target's peers. They can be reached the same way as himself
2. Contact one's own resolvers, and check resolver trust, and when all good, then establish DH secure channel
3. Hand over target, and signatures and then verify. Resolvers also act as the registration verification provider. they access remote network and verify
4. Hand over route and request resolution - route trust is also verified and if needed an alternate is returned
5. Find best route

# Now comes the messaging part

To the first node of mesa-caliber-shadow-4848, the following packet would be handed over

    business-hub-central-9999
    # [ Signatures, and other annotations ]                                                 // this is optional
    % [mesa-caliber-shadow-4848]
    . { [another-authorized-node-3939/somepath/inbox1 !update  | {Message incl attachment} ] , [ inbox2 & inbox3  !urgent |  {Message incl attachment} ] }
    * (Transport DTN commands)                                                              // including parallel channel commands

    
    