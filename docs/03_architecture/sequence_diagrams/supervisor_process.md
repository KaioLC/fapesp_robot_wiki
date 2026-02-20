```mermaid
sequenceDiagram
    autonumber

    participant systemd as systemd (robot supervisor)
    participant comp_mgmt as comp_mgmt
    participant robot_api as robot_api
    participant ext_access_agent as ext_access_agent
    participant ros2_orch as ros2_orch
    participant localization as localization
    participant nav2 as nav2
    participant observability as observability

    rect transparent
        Note over systemd,observability: Startup
        systemd->>observability: Start unit(observability)
        systemd->>comp_mgmt: Start unit(comp_mgmt)
        systemd->>robot_api: Start unit(robot_api)
        systemd->>ext_access_agent: Start unit(ext_access_agent)
        systemd->>ros2_orch: Start unit(ros2_orch)
        systemd->>localization: Start unit(localization)
        systemd->>nav2: Start unit(nav2)
        observability-->>systemd: Startup log active
        comp_mgmt-->>systemd: Unit active
        robot_api-->>systemd: Unit active
        ext_access_agent-->>systemd: Unit active
        ros2_orch-->>systemd: Unit active
        localization-->>systemd: Unit active
        nav2-->>systemd: Unit active
        systemd->>observability: Publish startup complete
    end

    rect transparent
        Note over systemd,observability: Supervision loop (every watchdog interval)
        loop every watchdog interval
            systemd->>systemd: Check status of all supervised units
            alt all units are UP
                systemd->>observability: Emit watchdog heartbeat(all units healthy)
            else one or more units are DOWN
                systemd->>observability: Log failure(down units)

                alt comp_mgmt is DOWN
                    systemd->>comp_mgmt: Restart unit(comp_mgmt)
                    comp_mgmt-->>systemd: Unit active
                end
                alt robot_api is DOWN
                    systemd->>robot_api: Restart unit(robot_api)
                    robot_api-->>systemd: Unit active
                end
                alt ext_access_agent is DOWN
                    systemd->>ext_access_agent: Restart unit(ext_access_agent)
                    ext_access_agent-->>systemd: Unit active
                end
                alt ros2_orch is DOWN
                    systemd->>ros2_orch: Restart unit(ros2_orch)
                    ros2_orch-->>systemd: Unit active
                end
                alt localization is DOWN
                    systemd->>localization: Restart unit(localization)
                    localization-->>systemd: Unit active
                end
                alt nav2 is DOWN
                    systemd->>nav2: Restart unit(nav2)
                    nav2-->>systemd: Unit active
                end

                systemd->>observability: Log recovery(updated unit states)
            end
        end
    end
```
