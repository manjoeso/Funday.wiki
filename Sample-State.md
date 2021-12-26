    {
            entities: {
                users: {
                    // user with id 1 will be the current user
                    // all three users will belong to the same workspace
                    1: {
                        id: 1,
                        email: 'goBills@buffalo.com',
                        name: 'Josh Allen',
                    },
                    2: {
                        id: 2,
                        email: 'football@buffalo.com',
                        name: 'Dawson Knox',
                    },
                    3: {
                        id: 3,
                        email: 'stevie@buffalo.com',
                        name: 'Stephon Diggs',
                    },
                    4: {
                        id: 4,
                        email: 'sports@buffalo.com',
                        name: 'Cole Beasly',
                    }
                },
                workspaces: {
                    38: {
                        id: 38,
                        title: 'The New Company'
                    }
                },
                boards: {
                    1: {
                        id: 11,
                        workspace_id: 38,
                        title: 'Marketing'
                    },
                    2: {
                        id: 12,
                        workspace_id: 38,
                        title: 'Operations'
                    }
                },
                projects: {
                    21: {
                        id: 21,
                        board_id: 11,
                        title: 'Create Website''
                    },
                    22: {
                        id: 22,
                        board_id: 11,
                        title: 'Advertising'
                    },
                    23: {
                        id: 23,
                        board_id: 12,
                        title: 'Update Online Store'
                    }
                },
                tasks: {
                    11: {
                        id: 11,
                        project_id: 21,
                        title: 'Create backend schema'
                    },
                    13: {
                        id: 13,
                        project_id: 21,
                        title: 'Create wireframe for frontend'
                    },
                    15: {
                        id: 15,
                        project_id: 22,
                        title: 'Develop google ads integration'
                    },
                    17: {
                        id: 17,
                        project_id: 23,
                        title: 'Re-design user interface'
                    },
                    19: {
                        id: 19,
                        project_id: 23,
                        title: 'Connect internal database to user facing stock'
                    }
                },
                users_tasks: {
                    41: { 
                        id: 41,
                        user_id: 1,
                        task_id: 11
                    },
                    42: { 
                        id: 42,
                        user_id: 2,
                        task_id: 11
                    },
                    43: { 
                        id: 43,
                        user_id: 3,
                        task_id: 13
                    },
                    44: { 
                        id: 44,
                        user_id: 4,
                        task_id: 13
                    },
                    44: { 
                        id: 44,
                        user_id: 1,
                        task_id: 17
                    },
                    45: { 
                        id: 45,
                        user_id: 3,
                        task_id: 19
                    }
                },
                users_workspaces: {
                    51: {
                        id: 51,
                        user_id: 1,
                        workspace_id: 38
                    },
                    52: {
                        id: 52,
                        user_id: 2,
                        workspace_id: 38
                    },
                    53: {
                        id: 53,
                        user_id: 3,
                        workspace_id: 38
                    },
                    54: {
                        id: 54,
                        user_id: 4,
                        workspace_id: 38
                    }
                },
            },
            ui: {
                loading: false,
                modal: 'signup' // false is no modal is open
            },
            session: {
                currentUserId: 1,
                // not sure if I need to add something here?
            }
            errors: {
                login: ["OOPS something went wrong"],
            }
        }