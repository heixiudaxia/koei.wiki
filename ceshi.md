private static Configuration convert(List<XmlConfig> xmlConfigs) throws Throwable {
        Configuration configuration = new Configuration();
        Iterator var2 = xmlConfigs.iterator();

        label90:
        while(true) {
            List xmlClassConfigs;
            do {
                if (!var2.hasNext()) {
                    return configuration;
                }

                XmlConfig xmlConfig = (XmlConfig)var2.next();
                boolean useCustomLogger = xmlConfig.isUseCustomLogger();
                configuration.setUseCustomLogger(useCustomLogger);
                List<XmlSceneConfig> xmlSceneConfigs = xmlConfig.getSceneConfig();
                if (null != xmlSceneConfigs) {
                    Iterator var6 = xmlSceneConfigs.iterator();

                    label54:
                    while(true) {
                        EventListener sceneListener;
                        TraceLogger traceLogger;
                        List xmlEvents;
                        do {
                            if (!var6.hasNext()) {
                                break label54;
                            }

                            XmlSceneConfig xmlSceneConfig = (XmlSceneConfig)var6.next();
                            Class contextClass = convertClass(xmlSceneConfig.getContextClass());
                            sceneListener = convertTraceListener(xmlSceneConfig.getListener());
                            String template = xmlSceneConfig.getTemplate();
                            traceLogger = LogTemplateManager.build(template, xmlSceneConfig.getTraceLogger(), contextClass, xmlConfig.isUseCustomLogger());
                            xmlEvents = xmlSceneConfig.getScenes();
                        } while(null == xmlEvents);

                        SceneDefinition sceneDefinition;
                        for(Iterator var13 = xmlEvents.iterator(); var13.hasNext(); configuration.addTraceDefinition(sceneDefinition)) {
                            XmlEvent xmlEvent = (XmlEvent)var13.next();
                            sceneDefinition = new SceneDefinition();
                            sceneDefinition.setContextClass(traceLogger.getContextClass());
                            sceneDefinition.setTraceLogger(traceLogger);
                            sceneDefinition.setRatio(xmlEvent.getRatio());
                            enrichTraceDefinition(sceneDefinition, xmlEvent);
                            if (null != sceneListener && sceneDefinition.getEventListener() == null) {
                                sceneDefinition.setEventListener(sceneListener);
                            }
                        }
                    }
                }

                XmlEventConfig xmlEventConfig = xmlConfig.getEventConfig();
                if (null != xmlEventConfig) {
                    String template = xmlEventConfig.getTemplate();
                    TraceLogger traceLogger = LogTemplateManager.build(template, xmlEventConfig.getTraceLogger(), (Class)null, xmlConfig.isUseCustomLogger());
                    List<XmlEvent> xmlEvents = xmlEventConfig.getEvents();
                    if (null != xmlEvents) {
                        Iterator var24 = xmlEvents.iterator();

                        while(var24.hasNext()) {
                            XmlEvent xmlEvent = (XmlEvent)var24.next();
                            EventDefinition eventDefinition = new EventDefinition();
                            eventDefinition.setTraceLogger(traceLogger);
                            eventDefinition.setRatio(xmlEvent.getRatio());
                            enrichTraceDefinition(eventDefinition, xmlEvent);
                            configuration.addTraceDefinition(eventDefinition);
                        }
                    }
                }

                xmlClassConfigs = xmlConfig.getConfigures();
            } while(null == xmlClassConfigs);

            Iterator var21 = xmlClassConfigs.iterator();

            while(true) {
                Class clazz;
                do {
                    if (!var21.hasNext()) {
                        continue label90;
                    }

                    XmlClassConfig xmlClassConfig = (XmlClassConfig)var21.next();
                    clazz = convertClass(xmlClassConfig);
                } while(null == clazz);

                Object configure = clazz.newInstance();
                if (configure instanceof EventRegister) {
                    EventDefinition[] eventDefinitions = ((EventRegister)configure).registerEvents();
                    if (null != eventDefinitions) {
                        EventDefinition[] var30 = eventDefinitions;
                        int var31 = eventDefinitions.length;

                        for(int var32 = 0; var32 < var31; ++var32) {
                            EventDefinition eventDefinition = var30[var32];
                            configuration.addTraceDefinition(eventDefinition);
                        }
                    }
                }

                configuration.addConfigure(configure);
            }
        }
    }